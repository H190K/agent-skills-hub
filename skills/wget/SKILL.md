---
name: wget
version: 1.0.0
author: Hasan Albehadili
description: "Fetch files or mirror trees with GNU wget without losing work to its traps: re-fetches save .1/.2 copies, redirect chains save under the original URL's name, -O leaves an empty file when the fetch fails, -np/robots/host-span pruning is silent (audit with --rejected-log or by diffing the landing tree), -N can hold stale files behind a same-second 304, and the 0-8 exit law has the bands scripts depend on. Use when scripting retrieval, spider-probing URLs, or mirroring. Measured live on 1.21.4."
---

# GNU wget — scripted retrieval, mirroring and headless probes, measured on 1.21.4

`wget` is the batch tool for fetching URL lists, timestamped mirrors and
recursive trees; interactive HTTP debugging belongs to the curl skill. This
page covers the parts of wget that bite scripts and agents: save-name churn,
silent recursion pruning, the exit-code bands, timestamping blind spots and
the mirror/convert workflow. Everything below was measured live on **GNU Wget
1.21.4 built on linux-gnu** (Ubuntu noble package `1.21.4-1ubuntu4.6`,
`--help` is 209 lines) with throwaway `python3 -m http.server` fixtures.
Flags shift across major versions — and **`wget2` is a different binary with a
different surface**: check which one you are invoking before applying any of
this.

## Exit codes are banded, and bands matter in scripts

`--help`-adjacent truth from the man page plus measured failures (all captured
unpiped, rc = the process exit status):

| Situation | rc | Evidence (verbatim) |
| --- | --- | --- |
| success | 0 | — |
| `--no-such-flag` | 2 | parse error — command-line/wgetrc/netrc parsing per the man page |
| missing URL (`wget` with no args) | 1 | generic band, not rc 2 |
| `file:///etc/hostname` | 1 | `file:///etc/hostname: Unsupported scheme.` |
| connection refused | 4 | `Connecting to 127.0.0.1:8199... failed: Connection refused.` |
| read timeout (`-T 1` against a 3 s response) | 4 | `Read error (Connection timed out) in headers.` |
| `https://` against an http-only port | 4 | `OpenSSL: error:0A00010B:SSL routines::wrong version number` |
| self-signed certificate | 5 | `ERROR: cannot verify 127.0.0.1's certificate` + `Self-signed certificate encountered.` |
| HTTP 401 with no credentials | 6 | `HTTP request sent, awaiting response... 401 Unauthorized` |
| HTTP 404 (GET or spider) | 8 | `ERROR 404: Not Found.` (GET) / `Remote file does not exist -- broken link!!!` (spider) |
| redirect cap exceeded | 8 | `20 redirections exceeded.` (loop) / `0 redirections exceeded.` (`--max-redirect=0`) |

The man page also warns that **pre-1.12 wget returned rc 0 for recursive
downloads regardless** — old scripts cannot trust the band. Band 3 (file I/O)
and band 7 (protocol error) were not produced by these fixtures; the man page
lists them as file-I/O and protocol-errors respectively.

Two bands worth calling out because they look alike and are not: **rc 4 is
network/connection**, rc 5 is **certificate verification** — a TLS handshake
against the wrong port lands in rc 4, a self-signed refusal lands in rc 5.

## All the chatter goes to stderr — even success

Measured with redirected streams on a fetch:

- `wget url >out.log 2>err.log` produced **0 lines on stdout and 7 on stderr**,
  including `Saving to: 'file.bin'`.
- `-q` silences everything (0/0 lines at rc 0); `-nv` prints one summary line,
  on stderr.
- Without a TTY the animated bar degrades to a percentage line such as
  `0K ... 100% 8.68M=0s` — grep for `%` instead of bar art.
- `-S` (or `--server-response`) prints the response headers indented under the
  `HTTP request sent, awaiting response...` line, then `Length:` and, in spider
  mode, `Remote file exists.`

## Save-name traps — the ones that overwrite nobody's work or copy it forever

| Behaviour | Measured |
| --- | --- |
| Plain re-fetch when the name exists | rc 0 and it saves **`file.bin.1`**; a third fetch saves `file.bin.2` — the counter increments, it never overwrites |
| `-O file` | always overwrites, no suffix (two `-O` runs → 1 file) |
| `-O file` on a **failed** fetch (404, rc 8) | the `-O` file still exists, **0 bytes** — a failed -O fetch truncates the target |
| Redirect chain (`/301a` → `/file.bin`) | saves under the **original URL's basename** — `Saving to: '301a'` containing `/file.bin`'s body; the landing file is not named after the redirect target |
| `--content-disposition` | without it, `/cdfile` lands as `cdfile`; with it as the attachment's `wanted-name.txt` (rc 0 both) |
| `-O -` | body on stdout, `Saving to: 'STDOUT'`, the chatter still on stderr |
| `-P prefix` | creates the prefix dir and lands `prefix/file.bin` |
| `-i -` | URL list read from stdin (both URLs fetched, rc 0) |

Scripts must therefore treat `file.1` files as *copies*, not retries: a plain
wget re-run leaves both generations on disk unless you use `-O` or clean first.

## Spider mode and method flags (headless probes)

`--spider` checks existence without saving (measured method trail from a
logging server: **spider sends HEAD**, not GET):

| Probe | rc | stderr |
| --- | --- | --- |
| `--spider` on 200 | 0 | `Remote file exists.` |
| `--spider` on 404 | 8 | `Remote file does not exist -- broken link!!!` |
| `--spider` on dead port | 4 | connection failure |

Method flags exist on 1.21.4: `--method=HEAD` (same truth, no file written,
rc 0) and `--method=POST --body-data='x=1'` — the logging server saw
`content-type: application/x-www-form-urlencoded`; `--body-file=FILE` is the
file-shaped sibling. The default request identifies as **`Wget/1.21.4`** —
bare, with no platform suffix (the `--version` banner does mention the build,
but the HTTP `User-Agent` does not); `-U 'my-agent/1.0'` reaches the wire
verbatim. Servers that filter on UA see exactly what you pin.

## Redirects follow, then save under the original name

`Location: /file.bin [following]` appears on stderr and the chain proceeds,
rc 0. The cap: default 20 (`20 redirections exceeded.` on a loop, rc 8);
`--max-redirect=0` refuses the very first hop (`0 redirections exceeded.`,
rc 8). Whatever the chain lands on, the file is named after the URL you
*asked for* (see the save-name table) — parse `Saving to:` from stderr, not
the URL, when scripting around filenames.

## Auth

| Input | Result |
| --- | --- |
| no credentials against a 401 | rc 6, `401 Unauthorized` |
| `--user=probe --password=...` | rc 0 (Basic auth verified against a logging server) |
| `http://probe:...@host/...` userinfo URL | rc 0 |
| `--ask-password` in a non-TTY session | prompt `Password for user 'probe':` printed, then rc 1 on EOF — **it prompts the terminal only and cannot run headless** |

`--user`/`--password` set both FTP and HTTP credentials (per `--help`); there
is no separate HTTP-only spelling on 1.21.4.

## Timestamping `-N` — and the same-second 304 blind spot

- The first `-N` fetch applies the server's `Last-Modified` as the local
  mtime: measured epochs matched to the second (1796104800 == 1796104800).
  `--no-use-server-timestamps` instead leaves `now` (measured age 0 s).
- `-N` sends `If-Modified-Since` (server-log verified). An unchanged file
  answers `304 Not Modified` and wget prints
  `File 'file.bin' not modified on server. Omitting download.` at rc 0. A
  locally-newer same-size file is omitted the same way.
- **The trap:** HTTP dates have 1-second resolution. When a remote file is
  rewritten within the same second as the local file's timestamp (scheduled
  scripts rewrite test fixtures constantly), the server answers 304 even
  though the **size changed** — and wget, which cannot see sizes through a
  304, keeps the stale local copy. Measured: local 138 bytes, remote 260,
  single `-N` re-run → `Omitting download.` at rc 0, local file unchanged.
  The manual's size comparison only fires on 200 responses. If content can
  churn that fast, compare lengths (`-S` shows `Length:` on stderr) or drop
  `-N` for those fetches.
- `-m` (mirror) implies `-N`.

## `-c` resume — full-body fallback on range-less servers

- On a complete file: `The file is already fully retrieved; nothing to do.`
  (rc 0). That check itself rides a `Range: bytes=<size>-` request (measured
  in the request log).
- With a truncated local file wget sends `Range: bytes=120-` — on a server
  without range support that answers 200 with the **full** body, wget
  re-downloads from zero and the final file is complete (measured: truncated
  to 12 bytes, final 21 = the full size, rc 0). No corruption, but no
  savings: never count on resume savings unless the server really answers 206.

## Recursion: depth, tree shapes, and silent pruning

- Depth model: `-l1` fetches every direct link of the start page but does not
  parse linked pages further; `-l2` adds the grandchild files (measured:
  `four.txt` reached only at `-l2` through `two.html`). Default `-l5`;
  `-m` means `-N -r -l inf --no-remove-listing` (per `--help`).
- Tree shape: a non-80 port lands in a **colon-suffixed host dir**
  (`127.0.0.1:8183/`); `-nH` drops it; `-nH --cut-dirs=1` additionally strips
  the first server path component (`sub/x` → `x`); `-nd` flattens everything
  (collisions across same-named files are your risk).
- **Refusals are silent.** With default verbosity and rc 0, the landing tree
  quietly misses: `-np` parent escapes (a nested page's `../file` never lands,
  nothing on stderr), robots exclusions (the refused link is never even
  requested — verified against a logging server), and cross-host links
  (recursion counts `localhost` and `127.0.0.1` as **different hosts**; the
  link is dropped without a word). Trust the file list, not the console —
  grep the server log or use `--rejected-log` (below).
- robots: every `-r` run fetches `robots.txt` first
  (`Loading robots.txt; please ignore errors.`); a missing one is a logged
  `ERROR 404: File not found.` that does not change rc. A **present**
  robots.txt is saved into the mirror like any other file (measured:
  `127.0.0.1:8182/robots.txt saved [25/25]` — expect a stray robots.txt in
  your output). The **top-level URL is fetched regardless** of robots; only
  recursive links are checked. There is no `--no-robots` flag on 1.21.4 —
  overrides go through `-e robots=off` (measured: recursion completes with
  everything present).
- `-A '*.txt' -R '*.html'`: rejected pages are still fetched and parsed for
  links but not saved (a rejected `two.html` still delivered `four.txt` two
  levels deep). `--accept-regex`/`--reject-regex` exist per `--help`.

### `--rejected-log` — the remedy for audit-grade recursion

```bash
wget -r --rejected-log reject.tsv "http://host:port/"
awk -F'\t' 'NR>1 {print $1, $2}' reject.tsv
```

One tab-separated row per rejected link (header `REASON U_URL... P_URL...`,
URLs percent-encoded), with **measured reasons**: `PARENT` for `-np` escapes,
`SPANNEDHOST` for foreign hosts, `ROBOTS` for robots.txt disallows, and
`BLACKLIST` observed when a link was re-discovered after its target had
already been fetched in the same run — so treat a row as a lead and diff the
landing tree for a final verdict.

## Mirror: `-m -p -k` and `--convert-links`

```bash
wget -m -p -k -K "http://host:port/"
```

Measured on a small tree: links inside fetched pages rewrite to **relative**
form (`href="one.txt"`, `href="sub/three.txt"`) while cross-host links stay
absolute (`href="http://localhost:8183/otherx.txt"`); every converted page
keeps its pre-conversion copy as **`X.orig`** (`index.html.orig`,
`two.html.orig` — that is `-K/--backup-converted`). Without `-K` the
conversion is irreversible in place.

## TLS notes

- Wrong-scheme TLS (https against an http port) fails fast with the OpenSSL
  `wrong version number` error at rc 4; a self-signed certificate is a
  verification failure at rc 5 (`Self-signed certificate encountered.`).
- `--no-check-certificate` fetches through it (rc 0), and
  `--ca-certificate=FILE` makes a private CA trusted — both measured against
  a self-signed fixture.
- `file://` has no equivalent: `Unsupported scheme.` at rc 1 (curl covers the
  local-file case).

## System config

- The noble system file `/etc/wgetrc` ships exactly one active line:
  `passive_ftp = on` (FTP-mode default; no HTTP effect).
- `~/.wgetrc` is the user file; `-e/--execute=COMMAND` is the per-run override
  channel (that is what `-e robots=off` is) and the man page warns rc 2 for
  broken `.wgetrc`/`.netrc` parsing.

## Recipes

Each recipe is self-cleaning and starts its own throwaway server; it needs
`wget` (distro package, e.g. `sudo apt-get install wget` on Ubuntu; a
root-free variant is `apt-get download wget` + `dpkg-deb -x`) and `python3`
for the fixture server.

### Recipe R1 — save-name suffix, -O overwrite, -O failure truncation

```bash
T="$(mktemp -d /tmp/wget_demo.XXXXXX)" || exit 1
P="${WGET_PORT:-8123}"
mkdir -m 755 "$T/doc"
printf 'demo-body-0123456789\n' > "$T/doc/f.txt"
cd "$T" || exit 1
python3 -m http.server "$P" --bind 127.0.0.1 --directory "$T/doc" >/dev/null 2>&1 &
SRV=$!
trap 'kill "$SRV" 2>/dev/null' EXIT
sleep 0.6
U="http://127.0.0.1:$P/f.txt"
wget "$U" >/dev/null 2>&1; r1=$?
wget "$U" >/dev/null 2>&1; r2=$?
echo "fetches rc=$r1/$r2 (want 0/0); copies:"; ls -1 f.txt*
echo "want: f.txt and f.txt.1 - the re-fetch is a new copy, not an overwrite"
wget -O out.txt "$U" >/dev/null 2>&1
echo "-O copies on disk: $(ls -1 out.txt* 2>/dev/null | wc -l) (want 1 - -O overwrites)"
wget -O ghost.txt "http://127.0.0.1:$P/nosuch" >/dev/null 2>&1; r3=$?
echo "404 rc=$r3 (want 8); -O file bytes after failure: $(stat -c %s ghost.txt) (want 0)"
kill "$SRV" 2>/dev/null
cd /tmp && rm -rf "$T"
```

### Recipe R2 — the exit-code band matrix

```bash
T="$(mktemp -d /tmp/wget_demo2.XXXXXX)"; P="${WGET_PORT:-8124}"
mkdir -m 755 "$T/doc"; printf 'demo body\n' > "$T/doc/f.txt"
python3 -m http.server "$P" --bind 127.0.0.1 --directory "$T/doc" >/dev/null 2>&1 &
SRV=$!
trap 'kill "$SRV" 2>/dev/null' EXIT
sleep 0.6
D="$(mktemp -d /tmp/wget_demo2b.XXXXXX)"; cd "$D" || exit 1
wget "http://127.0.0.1:$P/definitely-missing" >/dev/null 2>&1; echo "404 rc=$? (want 8)"
wget "http://127.0.0.1:$((P+1))/x" >/dev/null 2>&1; echo "refused rc=$? (want 4)"
wget --spider "http://127.0.0.1:$P/definitely-missing" >/dev/null 2>&1; echo "spider-404 rc=$? (want 8)"
wget --spider "http://127.0.0.1:$P/f.txt" >/dev/null 2>&1; echo "spider-200 rc=$? (want 0)"
wget --no-such-flag x >/dev/null 2>&1; echo "badopt rc=$? (want 2)"
wget >/dev/null 2>&1; echo "nourl rc=$? (want 1)"
kill "$SRV" 2>/dev/null
cd /tmp && rm -rf "$T" "$D"
```

### Recipe R3 — redirect naming and Content-Disposition

```bash
T="$(mktemp -d /tmp/wget_demo3.XXXXXX)"; P="${WGET_PORT:-8125}"
mkdir -m 755 "$T/doc"; printf 'redirected body\n' > "$T/doc/file.bin"
cat > "$T/srv.py" <<'PY'
import http.server, socketserver, sys, urllib.parse
DOC, PORT = sys.argv[1], int(sys.argv[2])
class H(http.server.SimpleHTTPRequestHandler):
    def __init__(self, *a, **kw): super().__init__(*a, directory=DOC, **kw)
    def log_message(self, *a): pass
    def do_GET(self):
        p = urllib.parse.urlparse(self.path).path
        if p == '/301a':
            self.send_response(301); self.send_header('Location', '/file.bin')
            self.send_header('Content-Length', '0'); self.end_headers(); return
        if p == '/cdfile':
            body = b'dl body'
            self.send_response(200); self.send_header('Content-Disposition', 'attachment; filename="wanted-name.txt"')
            self.send_header('Content-Length', str(len(body))); self.end_headers(); self.wfile.write(body); return
        super().do_GET()
socketserver.ThreadingTCPServer.allow_reuse_address = True
socketserver.ThreadingTCPServer(('127.0.0.1', PORT), H).serve_forever()
PY
python3 "$T/srv.py" "$T/doc" "$P" >/dev/null 2>&1 &
SRV=$!
trap 'kill "$SRV" 2>/dev/null' EXIT
sleep 0.6
cd "$T" || exit 1
wget "http://127.0.0.1:$P/301a" 2>redir.log; echo "redirect rc=$? (want 0)"
ls | sort
echo "landing name (want 301a, not file.bin): $(ls | grep -c '^301a$')"
wget --content-disposition "http://127.0.0.1:$P/cdfile" >/dev/null 2>&1
echo "disposition name (want wanted-name.txt): $(ls | grep -c 'wanted-name.txt')"
kill "$SRV" 2>/dev/null
cd /tmp && rm -rf "$T"
```

### Recipe R4 — -N timestamping and the 304/306-less -c fallback

```bash
T="$(mktemp -d /tmp/wget_demo4.XXXXXX)"; P="${WGET_PORT:-8126}"
mkdir -m 755 "$T/doc"; printf 'demo-body-0123456789\n' > "$T/doc/f.txt"
touch -d '2026-12-01 09:00:00' "$T/doc/f.txt"
python3 -m http.server "$P" --bind 127.0.0.1 --directory "$T/doc" >/dev/null 2>&1 &
SRV=$!
trap 'kill "$SRV" 2>/dev/null' EXIT
sleep 0.6
mkdir -p "$T/lib"; cd "$T/lib" || exit 1
U="http://127.0.0.1:$P/f.txt"
wget -N "$U" >/dev/null 2>&1; echo "first -N rc=$? (want 0)"
echo "mtime match (want equal): $(stat -c %Y f.txt) vs $(stat -c %Y "$T/doc/f.txt")"
wget -N "$U" >/dev/null 2>n.err; echo "second -N rc=$? (want 0)"
grep -m1 -i 'omitting' n.err
truncate -s 12 f.txt
wget -c "$U" >/dev/null 2>&1; echo "-c rc=$?; final $(stat -c %s f.txt) (want $(stat -c %s "$T/doc/f.txt") - full re-download, no append)"
kill "$SRV" 2>/dev/null
cd /tmp && rm -rf "$T"
```

### Recipe R5 — silent pruning surfaced by --rejected-log

```bash
T="$(mktemp -d /tmp/wget_demo5.XXXXXX)"; P="${WGET_PORT:-8127}"
mkdir -p -m 755 "$T/doc/secret"
printf '<html><body><a href="fine.txt">f</a> <a href="secret/hidden.txt">h</a> <a href="http://localhost:%s/open.txt">o</a></body></html>' "$P" > "$T/doc/index.html"
printf 'fine content\n' > "$T/doc/fine.txt"
printf 'hidden content\n' > "$T/doc/secret/hidden.txt"
printf 'open content\n' > "$T/doc/open.txt"
printf 'User-agent: *\nDisallow: /secret/\n' > "$T/doc/robots.txt"
python3 -m http.server "$P" --bind 127.0.0.1 --directory "$T/doc" >/dev/null 2>&1 &
SRV=$!
trap 'kill "$SRV" 2>/dev/null' EXIT
sleep 0.6
mkdir -p "$T/out"; cd "$T/out" || exit 1
wget -r "http://127.0.0.1:$P/" >/dev/null 2>&1
echo "rc=$? (want 0) - landing tree, expect fine.txt but NO hidden.txt/open.txt:"
find . -type f | sort
test ! -e "127.0.0.1:$P/secret/hidden.txt" && echo "silent-robots-skip confirmed (rc 0, file absent)"
echo "audit the refusals (want ROBOTS and SPANNEDHOST rows):"
wget -r --rejected-log rej.tsv "http://127.0.0.1:$P/" >/dev/null 2>&1
awk -F'\t' 'NR>1 {print $1, $2}' rej.tsv
REASONS=$(awk -F'\t' 'NR>1 {print $1}' rej.tsv | sort -u | tr '\n' ' ')
case "$REASONS" in *ROBOTS*SPANNEDHOST*|*SPANNEDHOST*ROBOTS*) echo "reasons-ok";; *) echo "reasons-MISSING (got: $REASONS)"; exit 1;; esac
echo "and robots=off + -H unlock everything (want all four):"
mkdir -p ../out2 && cd ../out2 || exit 1
wget -r -e robots=off -H "http://127.0.0.1:$P/" >/dev/null 2>&1
N=$(find . -type f | grep -cE 'hidden.txt|open.txt'); echo "unlocked count=$N (want 2)"
kill "$SRV" 2>/dev/null
cd /tmp && rm -rf "$T"
```

Note the second `-r` run lands in a **different empty directory**: a re-run
into the populated one would hit `f.txt.1`-style suffixes and a
`BLACKLIST`-reason rejected-log row for the re-discovered link.

### Recipe R6 — mirror with converted links and .orig backups

```bash
T="$(mktemp -d /tmp/wget_demo6.XXXXXX)"; P="${WGET_PORT:-8128}"
mkdir -p -m 755 "$T/doc/deep"
printf '<html><body><a href="two.html">2</a> <a href="assets.txt">a</a></body></html>' > "$T/doc/page1.html"
printf '<html><body><a href="deep/page3.html">3</a></body></html>' > "$T/doc/two.html"
printf '<html><body>deepest</body></html>' > "$T/doc/deep/page3.html"
printf 'asset\n' > "$T/doc/assets.txt"
python3 -m http.server "$P" --bind 127.0.0.1 --directory "$T/doc" >/dev/null 2>&1 &
SRV=$!
trap 'kill "$SRV" 2>/dev/null' EXIT
sleep 0.6
mkdir -p "$T/mir"; cd "$T/mir" || exit 1
wget -m -p -k -K "http://127.0.0.1:$P/" >/dev/null 2>&1; echo "mirror rc=$? (want 0)"
echo "converted hrefs (want relative form):"
grep -oE 'href="[^"]*"' "127.0.0.1:$P/page1.html"
echo "orig backups (want page1.html.orig):"
find . -name '*.orig' | sort
kill "$SRV" 2>/dev/null
cd /tmp && rm -rf "$T"
```

## Version hygiene

Measured on GNU Wget 1.21.4 (Ubuntu noble `1.21.4-1ubuntu4.6`). Version-bound
shapes worth re-checking on any other major: the rc bands and their wording,
`.1` suffix churn, redirect chains naming the file after the original URL,
`--method`/`--content-disposition` presence, spider issuing HEAD, the `.orig`
behaviour of `-K`, `robots.txt` being saved into the mirror, and the
same-second 304 staleness. `wget2` is a different program — do not carry any
of this to it without measuring. The man page's pre-1.12 note means legacy
machines can report rc 0 for failed recursion; treat exit codes from 1.11 and
older as unusable.
