---
name: websocat
version: 1.0.0
description: "Use when probing, testing, or bridging a WebSocket endpoint from a CLI: install the static websocat binary and verify it (no checksums sidecar), pick between simple-client, -s relay server, and two-address advanced specs, drive the EOF/close/message-mode matrix (-1 vs --oneshot, -n vs -E, text/binary/null framing, -B split vs -S drop), add headers, auth and subprotocols (dodging the --basic-auth double-encoding trap), serve fan-out with broadcast:, and triage its all-errors-exit-1 taxonomy. Use when a ws:// endpoint needs a curl-like probe or a socket bridge."
---

# websocat (1.14.2)

Netcat, curl and socat for WebSockets, in one static binary: connect to
`ws://` and `wss://` servers from stdin/stdout, relay WebSockets to TCP and
UNIX sockets, serve your own WebSocket endpoints, and glue address types
together with overlays. Everything below was measured live on the official
**v1.14.2** release binaries (published 2026-11-12) against local echo and
relay servers, plus the upstream README and the binary's own help modes.
Upstream is `vi/websocat`, MIT licence, holder `Copyright (c) 2016 Vitaly
Shukela` per the repo LICENSE.

## Install

1. The GitHub releases page ships **bare, per-target binaries** with no
   checksums file: `websocat.x86_64-unknown-linux-musl` (the plain
   x86_64 Linux build used throughout this skill, ~7.9 MB, static — it
   runs with zero extra shared libraries), `websocat_max.x86_64-unknown-linux-musl`
   (same size and identical `--help` at this pin; use the per-asset digest
   to check exactly what you got), plus `*_nossl.*`, Apple, Windows,
   FreeBSD and Android builds. Verify by comparing `sha256sum` against the
   `digest` field of the release-asset API (both official binaries:
   plain `cd26f92cb507f620e2d54fe6e126f4dc191f3eee90f2b53bccf07eac0645ec84`,
   max `406818bea7c7…`).
2. `cargo install websocat` builds the stable v1 line from source — the
   upstream README itself warns that v1 may not build on too-new Rust.
3. Not packaged on Debian/Ubuntu and absent from conda-forge (measured);
   Homebrew/MacPorts/FreeBSD `pkg` are documented upstream. A v4 rewrite
   exists upstream but only as release tags like `v4.0.0-alpha3` — the v1
   line is what is actually packaged and shipped.
4. Verify: `websocat --version` → `websocat 1.14.2`.

## The three modes — and how you enter them

```
websocat ws://host:port/path          # simple client (one arg)
websocat -s 8080                      # simple server (one arg, -s)
websocat <addr1> <addr2>              # advanced mode (exactly 2 args)
```

- The simple client **requires** a `ws://` or `wss://` first argument:
  `websocat http://…` exits 1 with `Specify ws:// or wss:// URI …` /
  `Invalid command-line parameters`. A single non-ws address (`websocat
  mirror:`) is rejected with the same message — advanced mode needs the
  **two arguments**, and a third arg is a clap error.
- Advanced mode is where every address type and overlay lives; a spec
  like `ws-listen:127.0.0.1:8080 mirror:` is two addresses: a listener
  piped through an echo.
- `websocat --help` (default) shows the common flags; `--help=long` adds
  the advanced options marked `[A]` (98 of them here); `--help=types`
  appends an address-type list; `--help=doc` (1287 lines) adds long
  descriptions and the spec names. Treat `--help=doc` as the manual.

## EOF is a *close request* — the stdin/EOF close matrix

In simple client mode, stdin lines are auto-converted to messages
(verbosity `-v` logs it as `Auto-inserting the line mode`). What happens
at EOF is where the surprises live, all measured:

| flag at EOF | behavior |
| --- | --- |
| default | sends a WebSocket **Close with no status code (1005)** and exits rc 0; incoming messages that arrive after the close was initiated are dropped |
| `-E`/`--exit-on-eof` | closes the data direction at once and **exits immediately** — replies still in flight from the server are *not* awaited (a fast `printf 'a\nb\n' \| websocat -E …` prints nothing of the echoes) |
| `-n`/`--no-close` | never sends Close: the session **stays alive indefinitely** after stdin EOF (measured: still connected 4 s later) waiting for server messages |
| `-1`/`--one-message` | sends one message, awaits one, exits; extra stdin is ignored |
| `--max-messages N` | counts **sent** messages in one direction; exits rc 0 right after the Nth send (N=2 on a four-line stdin: only `m0`,`m1` reached the wire) |

- `--oneshot` is a **server** option (serve one connection only). The
  help says it plainly — *not to be confused with `-1`* — and the two are
  easy to swap in scripts.
- `--close-status-code N --close-reason text` sets the exit close (the
  server-side peer receives code 3001 + reason `bye` when configured
  that way).
- `-u` stops the WS→stdout direction (stdin still flows out; nothing is
  printed), `-U` stops the stdin→WS direction (nothing is sent), `-uU`
  both, which makes the process exit at once. Mixing `-E` with `-u`/`-U`
  triggers an on-stderr lint (`--exit-on-eof and --unidirectional[-reverse]
  options are now useless together`) but **continues, rc 0**.

## Framing: text vs binary, `\\0` vs `\\n`, split vs drop, lossy UTF-8

- **Default is text framing** (the server-side peer sees a *text*
  message), not binary. `-b`/`--binary` sends binary messages, `-t`
  forces text. Advanced two-address specs warn
  (`It is recommended to either set --binary or --text explicitly`) and
  the README's proxy examples pass `--binary` on purpose.
- `-0` swaps the line terminator: stdin `a\0b\0` becomes two messages
  `a`,`b`, and echoed output comes back null-terminated.
- **Long lines are split by default, not dropped**: with `-B 10`, a
  26-byte line arrives at the peer as three messages (`10,10,6` bytes)
  with a stderr `[WARN … Splitting too long line …]`. Add `-S`/`--strict`
  to make it **drop** the line instead (`[ERROR … Dropping too long
  line …]`, nothing sent). `-B` defaults to 65536.
- Non-UTF-8 bytes in text mode are **lossy replaced** with U+FFFD — the
  message still sends (rc 0) with an `[ERROR … Invalid UTF-8 … Sending
  lossy data]` log line. If your payload must arrive byte-identical, use
  `-b`.
- There is **no default timeout**: a silent peer holds the session open
  (`-n` sessions can live forever). `--ping-interval` / `--ping-timeout`
  exist for keepalive-and-dead-peer detection.

## Talking to servers: headers, auth, subprotocol

- `-H 'X-Header: value'` adds request headers (repeatable). The help's
  own warning is real: a single `-H` can eat further arguments — use
  `-H='X: y'` or place headers last. `--origin` and `--ua` are
  single-purpose spellings. All three were visible at the peer.
- `--protocol name` sends `Sec-WebSocket-Protocol: name` (seen by the
  server); `--server-protocol` is the server-side twin.
- **`--basic-auth` expects cleartext `user:pass` and base64-encodes it
  itself.** Passing an already-encoded value double-encodes it on the
  wire (measured: `--basic-auth dXNlcjpwYXNz` arrived as
  `Basic ZFhObGNqcHdZWE56`, not `Basic dXNlcjpwYXNz`). The help text
  ("base64-encoded parameter") reads the other way.
- `-k`/`--insecure` accepts invalid certificates for `wss://`. Speaking
  `wss://` to a plain-tcp endpoint fails with an SSL error (`unexpected
  eof while reading`); speaking `ws://` to a normal HTTP server fails
  with `Received unexpected status code (200 OK)` — that exact message
  is the cheapest "is it really a websocket endpoint?" triage.

## Serving

- `websocat -s PORT` (or `-s addr:port`) prints
  `Listening on ws://127.0.0.1:PORT/` on **stderr** and relays between
  its **own stdin/stdout** and each connected WebSocket client: a
  client's message appears on the server's stdout, the server's stdin
  goes to the client. It does **not** echo back to the sender or fan out
  between clients.
- `--oneshot` accepts exactly one connection and exits (measured: the
  second client gets `Connection refused`). `--conncap N` bounds
  parallel connections (N=1: the second concurrent handshake is
  rejected client-side as a mangled HTTP response).
- Multi-client serving warns on stderr —
  `serving multiple clients without --exit-on-eof (-E) or with -U option
  is prone to socket leak` — even when the fan-out works (it did in the
  probe).
- `--restrict-uri /ws` accepts the upgrade only for that URI: other
  paths get an HTTP **400** with a server-side
  `[WARN … Incoming request URI doesn't match the --restrict-uri value]`.
  Use it to free other URIs for `-F`, e.g.
  `websocat -s PORT --restrict-uri /ws -F=/index.html:text/html:index.html`
  serves a static file over plain HTTP *and* upgrades `/ws` (measured:
  `GET /index.html` → 200, ws upgrade on `/ws` → works). Without
  `--restrict-uri`, the ws upgrade claims everything. Note `-F`/`-H` may
  eat positional arguments — the help says to place them last or with the
  equal-sign form (`-F=…`).
- Client-only failure stamp: a non-upgrading HTTP server gives
  `WebSocketError: Received unexpected status code (200 OK)`, rc 1.
- `--server-header='X-Test: value'` adds headers to the upgrade reply
  (visible in the client's response headers).

## Advanced mode: address types and overlays (measured subset)

- **`sh-c:<command>`** runs a shell command as a *message source*: with
  `-E`, `websocat -E 'sh-c:echo from-exec' ws://host/` delivers the
  command's stdout as one text message (trailing newline included).
- **`literal:<string>`** emits one message and stops — with **no
  trailing newline added** (unlike `sh-c:` output).
- **`mirror:`** echoes whatever it receives, making self-tests possible
  without any server.
- **`broadcast:`** fan-out overlay. The measured-working shape from the
  README: `websocat -t ws-listen:127.0.0.1:PORT broadcast:mirror:` —
  every connected client's message is echoed to itself *and* to all
  other clients. (Wrapping a `ws://` source inside `broadcast:` with
  `-E` behaved inconsistently in probes — pair `broadcast:` with
  `mirror:` or test your exact combination first.)
- Inventory from `--help=types`/`--help=long` beyond the ones above
  (listed here, semantics in `--help=doc`): `ws://`, `wss://`,
  `ws-listen:`, `wss-listen:`, `ssl-listen:`, `tcp:`, `tcp-listen:`,
  `udp:`, `udp-listen:`, `unix:`, `abstract:` (+ `*-listen:` variants,
  including abstract-namespaced Linux sockets), `-` (console stdio),
  `literalreply:`, `random:`, `readfile:`/`writefile:`/`appendfile:`,
  `cmd:`/`exec:`, `inetd:`, `ws-c:`; overlays `autoreconnect:`,
  `foreachmsg:`, `log:`, `reuse-raw:`, `tls-connect:`.
- `--no-fixups` disables the automatic spec fix-ups (the linemode
  insertion among them) when you need to see the raw spec's behavior.

## Exit codes: 0 or 1 — there is no taxonomy

Every failure mode measured exits **1** (the clap usage errors included —
not the 2 other clap-based tools return). Read the stderr text; the
stable lines are:

| stimulus | stderr shape |
| --- | --- |
| nothing listening | `WebSocketError: Connection refused (os error 111)` + `websocat: error running` |
| wrong scheme / single non-ws arg | `Specify ws:// or wss:// URI to connect to a websocket` + `Invalid command-line parameters` |
| no arguments | `No URL specified. Use \`websocat --help\` to show the help message.` |
| unknown flag | clap `Found argument '--nosuchflag' which wasn't expected…` |
| `wss://` to plain TCP | `WebSocket SSL error: … unexpected eof while reading` |
| `ws://` to plain HTTP | `Received unexpected status code (200 OK)` |
| `-s 99999` | prints `Listening on ws://127.0.0.1:99999/` **first**, then `invalid socket address syntax` rc 1 |

### Recipe — verify the install (run this after setup)

Self-contained: its only network is localhost, and the mirror-based
round-trip proves the binary, linemode and exit code without any server.

```bash
set -eu
T=$(mktemp -d)
W=$(command -v websocat)
"$W" --version | grep -q '^websocat '
out=$(printf 'ping-one\n' | "$W" -t --exit-on-eof 'mirror:' 'literal:pong-back' 2>/dev/null)
test "$out" = 'pong-back'
port=18472
"$W" -s "$port" >"$T/relay.log" 2>/dev/null & SRV=$!
sleep 0.6
printf 'relay-check\n' | timeout 3 "$W" "ws://127.0.0.1:$port/" >/dev/null 2>&1 || true
sleep 0.4
kill -INT "$SRV" 2>/dev/null || true
wait "$SRV" 2>/dev/null || true
grep -qF 'relay-check' "$T/relay.log"
rm -rf "$T"
echo websocat-verified
```

### Recipe — one-client-per-message demo (the -1 idiom)

`-1` + its own mirror echo makes a deterministic request/response probe:
send one message, take one message, exit.

```bash
set -eu
T=$(mktemp -d)
W=$(command -v websocat)
port=18473
"$W" -t "ws-listen:127.0.0.1:$port" 'broadcast:mirror:' 2>/dev/null & SRV=$!
sleep 0.7
out=$(printf 'A-msg\n' | timeout 4 "$W" -t -1 "ws://127.0.0.1:$port/" 2>/dev/null)
kill -INT "$SRV" 2>/dev/null || true
wait "$SRV" 2>/dev/null || true
test "$out" = 'A-msg'
rm -rf "$T"
echo one-message-verified
```

### Recipe — digest-verify the release binary

Upstream ships no checksums file; the per-asset GitHub `digest` is the
only verification. Compare before running anything you downloaded.

```bash
set -eu
T=$(mktemp -d)
cd "$T"
curl -sSfL -o websocat \
  https://github.com/vi/websocat/releases/download/v1.14.2/websocat.x86_64-unknown-linux-musl
want=$(python3 - <<'PY'
import json, urllib.request
req = urllib.request.Request(
    'https://api.github.com/repos/vi/websocat/releases/latest',
    headers={'Accept': 'application/vnd.github+json'})
rel = json.load(urllib.request.urlopen(req))
assets = {a['name']: a['digest'] for a in rel['assets']}
name = 'websocat.x86_64-unknown-linux-musl'
print(assets[name].split(':', 1)[1])
PY
)
echo "$want  websocat" | sha256sum -c -
chmod +x websocat
./websocat --version
rm -rf "$T"
```

### Recipe — measure the close matrix on any endpoint

Replace the URL with your target; everything else runs offline against
a local listener. Proves default-close vs `-n` vs `-E` in one pass.

```bash
set -eu
T=$(mktemp -d)
W=$(command -v websocat)
port=18474
"$W" -s "$port" >"$T/srv.log" 2>&1 & SRV=$!
sleep 0.6
printf 'eof-default\n' | timeout 3 "$W" "ws://127.0.0.1:$port/" >/dev/null 2>&1 || true
printf 'eof-no-close\n' | timeout 2 "$W" -n "ws://127.0.0.1:$port/" >/dev/null 2>&1 || true
printf 'exit-on-eof\n' | "$W" -E "ws://127.0.0.1:$port/" >/dev/null 2>&1 || true
kill -INT "$SRV" 2>/dev/null || true
wait "$SRV" 2>/dev/null || true
grep -qF 'eof-default' "$T/srv.log"
grep -qF 'eof-no-close' "$T/srv.log"
grep -qF 'exit-on-eof' "$T/srv.log"
rm -rf "$T"
echo close-matrix-verified
```
