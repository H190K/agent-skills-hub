---
name: curl
version: 1.0.0
author: H190K
license: MIT
description: "Use when a coding agent must talk to HTTP(S) from a shell with curl - fetch or download, POST/PUT/JSON bodies, auth, cookies, redirects, retries, header surgery, or debugging a failing endpoint. Pins the exit-code reality (every HTTP error is rc 0 until --fail), retry's transient set with its per-retry -m and rewind traps, the -d/--json separator mechanics, the POST-to-GET redirect downgrade, and -X HEAD's timeout trap; measured live on curl 8.5.0."
---

# curl — the shell HTTP client measured beyond its man page

`curl` ([curl.se](https://curl.se), MIT-style licence, copyright Daniel Stenberg) is the
HTTP(S) client every agent already has. This page is original work measured live on
**curl 8.5.0** (`8.5.0-2ubuntu10.16`, libcurl 8.5.0 with OpenSSL/3.0.13, zlib, brotli,
zstd, nghttp2). Verify yours with `curl --version` — the features line decides which
claims below apply; `--json` (7.82+), `--fail-with-body` (7.76+), `%header{}` (7.84+)
and `%{method}` (7.84+) are absent from older distro builds, so check before quoting.

For a friendlier HTTP CLI see the `xh` skill; for raw websockets the `websocat` skill.

## The exit-code reality — the first thing scripts get wrong

**Every HTTP response code is success.** `curl -s https://host/404` returns rc **0**
(measured on 404, 401, 500, 503) and prints whatever body came with it. Only transport
problems turn into non-zero rc:

- **0** — success, including any 4xx/5xx body unless `--fail`
- **2** — early refusal measured: `-d` **and** `-F` in one command on 8.5 ends rc 2 *with no message on stderr even under `-sS`*
- **3** — malformed URL: measured `-G -d 'k=x y'` (the space survives into the URL)
- **6** — unresolvable host
- **7** — connection refused (immediate)
- **22** — `--fail` saw an HTTP error code; `-i`/`-I` keep rc 22 but still print the header block (measured: a 119-byte header-only output on a 404)
- **23** — failed writing: measured **twice silently**: `-OJ` onto an already-existing file (empty stderr), and `--retry` rewinding its output into `-o /dev/null`
- **28** — deadline: `-m`, `--connect-timeout`, and the `-X HEAD` trap (below)
- **47** — redirect cap hit: `--max-redirs 0` on a redirect
- **52** — server received the request then closed with **empty reply** (clean close, zero bytes) — distinct from…
- **56** — …server accepted and **reset** without reading
- **60** — TLS certificate problem (message on stderr only with `-sS`; plain `-s` silences it)
- **63** — `--max-filesize` exceeded; nothing is written

`--fail` (alias `-f`) then maps 4xx/5xx to rc 22 and **drops the body**;
`--fail-with-body` (7.76+) keeps the body with the same rc (measured both). To script
against the code itself, `-w '%{http_code}'` after any outcome:

```bash
code=$(curl -s -o /dev/null -w '%{http_code}' https://example.com) || true
# code=200 even when the page 404s: read $code, not $?
```

And a **broken `-w` format is silent**: 8.5 prints `curl: unknown --write-out variable:
'bogus'` to stderr, performs the transfer anyway, writes *nothing* for the format, and
exits 0 (measured). If a `-w` grep came back empty, look for that stderr line first.

## Methods, bodies and the data-option separator mechanics

- `-d` makes it a **POST** with `Content-Type: application/x-www-form-urlencoded`
  (measured). Multiple `-d` are **joined with `&`** in the given order: `a=1`, `b=2`
  → body `a=1&b=2`.
- `-d @file` and `-d @-` (stdin) work (measured both).
- `--data-urlencode` form-encodes: `q=a&b` → `q=a%26b`; with `-G` a space becomes `+`
  (measured `k=x+y` in the query string).
- `-G` moves `-d` data into the query string but performs **no URL encoding** —
  `curl -G -d 'k=x y' URL` dies rc 3 (measured). Always pair with
  `--data-urlencode`.
- `-F` sends multipart with a boundary; `-F 'name=@file'` attaches. It works alone
  (measured 200). Mixing `-d` with `-F` is refused rc 2 with no message (measured).
- `--json '{"x":1}'` sets `Content-Type: application/json` **and**
  `Accept: application/json` (measured); an explicit `-H 'Content-Type: text/plain'`
  overrides it (measured).
- **The separator belongs to each chunk.** Adding a `-d` chunk writes its own `&`
  before itself; a `--json` chunk writes none. So multiple `--json` payloads
  concatenate raw (`{"a":1}{"b":2}` — invalid JSON, measured) and mixed orders give
  `{"j":1}&k=2` or `k=2{"j":1}` (both measured, both broken payloads). Build one
  `--json` string instead.
- `-X` only relabels the method. The trap: **`-X HEAD` is not a real HEAD** — curl
  still waits for a `Content-Length`-sized body and stalls at `-m` with rc 28 even
  though `-w` reports `{http_code} 200` (measured on a plain-file endpoint). Use the
  dedicated `-I` for HEAD (`-I` completes normally, rc 0).
- `-X PUT -d 'raw'` sends the PUT with that body (measured: `raw_len` 3).
- `-T file` is the upload form (PUT).

## Redirects

- Without `-L` you receive the **3xx response itself**: rc 0,
  `%{num_redirects}` 0 (measured 301).
- `-L` follows (the man page's default cap is 50); `--max-redirs 0` on a redirect
  ends rc **47** (measured).
- **Method downgrade**: with `-L`, a POST + `-d` is re-issued as a **GET without the
  body** across a 301 (measured: the target saw `"method": "GET"`); 307 and 308
  preserve both method and body (measured on both).

## Retry — where curl quietly surprises you

- `--retry N` re-issues on **transient** errors: timeouts, FTP 4xx and HTTP **408,
  429, 500, 502, 503, 504** — measured: 503 and 429 each re-issued (3 total requests
  at `--retry 2`), 404 never (18 ms, no retry).
- `--retry-connrefused` adds connection-refused (3 attempts measured, then rc 7);
  without it a refused connection is not retried (immediate rc 7 measured).
- `--retry-all-errors` only kicks in where curl has a **registered failure** — for
  HTTP codes that means adding `--fail` (measured: 404 retried with
  `--fail --retry-all-errors`, not without).
- **Output handling per attempt differs** (all measured):
  - to **stdout**: every attempt's body is appended (3× `status-503`);
  - to a **file** (`-o`): rewound, the file holds only the last attempt's body;
  - to **`-o /dev/null`**: rewinding fails → rc **23** after the retries.
- `--retry-delay 1` fires a fixed 1 s cadence; the default delay grows per attempt
  (upstream man page).
- **`-m` is per transfer, not per chain**: each retry gets a fresh `--max-time`.
  Measured: 3 retries × `-m 2` against a 5 s handler ran **15 s** — the deadline
  never bounded the chain. `--retry-max-time` bounds only the *span between*
  attempts: an in-flight transfer finishing after the deadline still returns its own
  rc (measured rc 0 at 5 s with `-retry-max-time 2` and one attempt only).

## Timeouts

- `--connect-timeout 2` against an unroutable address → rc 28 at ~2 s; a **refused**
  connection skips the deadline entirely (immediate rc 7, measured side by side).
- `-m 1` against a 3 s handler → rc 28 at ~1 s (measured, whole-transfer cap).

## Downloads and files

- `-o -` prints to stdout; with several URLs and repeated `-o -` the bodies arrive
  back-to-back on one line (measured) — parse accordingly.
- `-O` derives the filename from the URL's last path segment **with the query
  stripped** (measured: `…/download/40?x=1` → file `40`).
- `-OJ` renames from `Content-Disposition` (measured: saved as `renamed.bin`) but
  **refuses to overwrite an existing file, rc 23, no message** (measured).
- `--create-dirs -o d1/d2/f` builds missing parents (measured).
- `-C -` resumes: curl sends `Range: bytes=10-` after a truncated 40-byte file and
  the transfer completes with a 206 + `Content-Range: bytes 10-39/40` (measured);
  `file://` URLs resume the same way (measured) — handy for deterministic recipes —
  but the same-file resume (target is also the content source) is a silent no-op
  (measured rc 0, file untouched).
- `--max-filesize 5` against a 40-byte body ends rc 63 before writing (measured).
- `--compressed` adds `Accept-Encoding` and **transparently decodes**; without it the
  raw bytes land in the file with the gzip magic `1f 8b` (measured side by side).
- `--unix-socket /path/echo.sock http://localhost/echo` works with the plain
  `http://` scheme and ignores the host (measured). Lab lesson: a server must
  **unlink the stale socket file on startup** — we deleted the file under a-bound
  server once and every later connection failed rc 7 until restart.

## Headers, cookies, auth

- `-H 'Name: value'` adds; **`-H 'Name:'` removes/suppresses** — the default
  `Accept: */*` disappears (measured) and a custom `X-Nil:` is not sent at all
  (measured); `-H 'Name;'` (semicolon) sends the header with an **empty value**
  (measured `X-Nil: ""`).
- `-H 'Host: other.example'` overrides the Host header on plain http (measured).
- `-A` sets the user agent; the default wire identity is `curl/8.5.0` with
  `Accept: */*` (measured on the server echo).
- Cookies: `-b 'x=1; y=2'` sends them inline (measured); **nothing is stored unless
  `-c jar.txt`** (Netscape-format jar, measured); `-b jar.txt` replays it (measured).
- `-u user:pass` sends preemptive Basic (before any 401, measured); `-u` splits at
  the **first colon only** (`-u 'u:p:word'` → password `p:word`, measured); an empty
  password is `-u 'user:'` (measured); URL-embedded
  `http://user:pass@host` behaves the same (measured); `--netrc-file f` reads
  `machine host login L password P` (measured).

## URL globbing and multi-request

- `{one,two}` and `[1-3]` expand into separate requests (measured 2 and 3);
  `[004-006]` keeps **zero padding** (`z004 … z006`, measured).
- `-g` disables globbing: one literal request with the brackets in the URL
  (measured).
- `-o 'out#1.txt'` consumes the current expansion per request (#1 = the brace value;
  measured `outa.txt`/`outb.txt` from `{a,b}`).
- `--next` starts a new request with fresh options inside one invocation (measured:
  GET then `-d` POST, two requests).
- `--parallel` runs the URL batch concurrently (measured).
- `--resolve probe.local:PORT:127.0.0.1` pins a name for local testing (measured).

## Debugging

- `-v` writes the whole wire log to stderr (request/response headers, TLS lines);
  `--trace-ascii FILE` to a file instead.
- `-i` prepends the response headers to the body; `-D FILE` writes the response
  headers to a file while the body streams elsewhere (measured 206 + Content-Range).
- `-s` suppresses the progress meter **and error messages** (rc 28 with a 0-byte
  stderr, measured); `-sS` keeps the `curl: (28) …` line (measured 77 bytes).
- Write-out variables verified on 8.5: `%{http_code}`, `%{method}`, `%{exitcode}`,
  `%{num_redirects}`, `%{num_connects}`, `%{http_version}`, `%{json}` (all metrics as
  one JSON object), `%header{content-type}` (case-insensitive lookup of a response
  header). `-w` output is printed **once per transfer** — with several URLs you get
  several blocks.

## Recipes

### Recipe 1: fetch with a real status gate

```bash
cd "$(mktemp -d)" &&
code=$(curl -fsS -o /dev/null -w '%{http_code}' https://example.com) &&
[ "$code" = 200 ] &&
echo "ok status-gate: $code"
```

### Recipe 2: JSON POST with header echo verification

postman-echo returns the request's headers as JSON inside the response body — this
proves the custom header and the JSON content-type actually crossed:

```bash
curl -fsS --json '{"probe":true}' -H 'X-Curl-Probe: yes' https://postman-echo.com/post |
  grep -qi 'x-curl-probe' &&
echo "ok json-post"
```

### Recipe 3: retry + refused connection, asserted rc

```bash
rc=0
curl -sS --retry-connrefused --retry 1 --retry-delay 1 -o /dev/null \
  http://127.0.0.1:59999/ 2>/dev/null || rc=$?
[ "$rc" = 7 ] &&
echo "ok refused-retry: rc=$rc"
```

### Recipe 4: deterministic download + resume over file://

```bash
d=$(mktemp -d) && cd "$d" &&
seq 1 20 > src.txt && orig=$(wc -c < src.txt) &&
curl -fsS -o dst.txt "file://$d/src.txt" &&
head -c 25 dst.txt > part && mv part dst.txt &&
curl -fsS -C - -o dst.txt "file://$d/src.txt" &&
[ "$(wc -c < dst.txt)" -eq "$orig" ] &&
echo "ok file-resume: $orig bytes restored"
```

(Keep the source and target distinct: resuming onto the very file that is the
content source silently no-ops over file:// — measured, rc 0, file unchanged.)

### Recipe 5: URL globbing with -o '#1'

```bash
d=$(mktemp -d) && cd "$d" &&
printf A > ga.txt && printf B > gb.txt &&
curl -fsS -o 'out#1' "file://$d/g{a,b}.txt" &&
[ "$(cat outa)" = A ] && [ "$(cat outb)" = B ] &&
echo "ok glob-o1"
```

### Recipe 6: header surgery verified by an echo service

```bash
curl -fsS -H 'Accept:' -H 'X-Empty;' https://postman-echo.com/headers |
  grep -Eqi 'x-empty' &&
echo "ok header-surgery"
# the same echo contains no accept key: grep -qi '"accept"' would report nothing
```

## Version honesty

Everything above was measured in-process on the distro curl 8.5.0 build
(`8.5.0-2ubuntu10.16`) against local Python HTTP/TLS probe servers plus example.com
and postman-echo for the two network recipes. Error strings and rc values are
version-specific — 8.x behaviour of `--retry`'s output rewind and the `-d`/`-F`
refusal in particular are new-ish; re-run the probes of this page with
`curl --version` before quoting them against an older build. The upstream man page
(curl.se/docs/manpage.html) remains the full flag reference; this page documents the
places it goes wrong in practice.
