---
name: ss
description: "Use when a task needs socket or connection facts on Linux (netstat replacement): default output is connected-only across every family (Netid column includes unix), -t/-u/-x/-l/-a/-4/-6 selects, the dport/dst/sport and state filter grammar with and without parens (state filters drop the State column), -s totals, -e/-i/-o detail columns, numeric vs resolved naming (-n, -r), rootless -p limits, and the CAP_NET_ADMIN wall that blocks ss -K socket kills. Measured live on iproute2 6.1.0."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# ss — socket state without guessing

`ss` (iproute2) reads kernel socket tables directly; it replaced netstat everywhere Linux. The
learning curve is the filter grammar and the silent column changes a state filter causes. Every
claim below was measured live on iproute2 `ss 6.1.0` (Ubuntu noble, unprivileged user).

## Install and invocation basics

- `apt install iproute2`. `ss --version` → `ss utility, iproute2-6.1.0`, rc 0.
- **Bare `ss` lists connected sockets of every family** — the `Netid` column says which
  (`u_str` = unix stream; absent = tcp). It shows *only connected* sockets; listening and
  unconnected ones need `-l`/`-a` (measured: 27 `-t` lines vs 72 lines with `-t -a`).
- `ss -t` tcp only; `-u` udp; **-x** unix-only; `-4`/`-6` address-family filters; **-l**
  listening only; **-a** all states; **-n** numeric everything (ports show as `443` instead of
  `https`); **-r** the opposite — resolves hostnames and service names
  (`192.168.10.233` → `host.lan`, `443` → `https`).
- Columns: `State Recv-Q Send-Q Local Address:Port Peer Address:Port [Process]`. On **LISTEN**
  rows `Recv-Q` is the accept backlog (man-law; on established rows it's the receive queue).

## Filters — the grammar that actually matters

- Single comparators work bare (no parens): `ss -tn dport = :443`, `ss -tn dst = 1.1.1.1`.
  Parens are needed once you group or add more conditions:
  `ss -tn '( dport = :443 )'`, `ss -o state established '( dport = :443 )'`.
- Service names from /etc/services are accepted in filters even without `-n`.
- **A `state X` filter silently drops the State column from the output** —
  `ss -tn state established` headers with `Recv-Q Send-Q …` only; scripts parsing columns by
  position break. Filter-without-state keeps the column.
- Unknown state → `ss: wrong state name: bogus-state` and a nonzero exit (a pipe consumer masks
  the code; check `$?` directly). Valid names incl `established listening closed all`.
- Empty match set is fine: `ss -tn '( dport = :0 )'` → header only, rc 0.
- Ports accept `:name`/`:number`; hosts take IPs or resolved names (with `-r` shapes matching).

## Detail columns

- **-o** appends kernel timers per socket: `timer:(keepalive,15sec,0)`.
- **-e** adds verbose internals (socket inode `ino:`, `sk:` pointer, cgroup ids).
- **-i** (tcp) exposes the tcp-info block: cc algorithm (`cubic`), `wscale`, `rto`, `rtt`,
  `cwnd` — the health data for "is this connection dying" questions.
- **-m** shows socket memory accounting (skmem, manual on exact fields).
- **-p** — process names/column — is **limited rootless**: sockets owned by other users show an
  empty Process column; only your own processes' sockets get names without privileges.
- **-s** = totals block: `Total: 1147` plus per-transport rows (TCP with `estab / closed /
  timewait` counts, UDP, RAW, INET) across IPv4/IPv6 columns — the fastest "what does the socket
  surface look like" probe.
- `-N NSNAME` enters a netns (needs it to exist; measured open failure shape is non-fatal on
  stderr with the usage list); `-Z` needs SELinux (`ss: SELinux is not enabled.`).

## What rootless ss cannot do

- **`ss -K` (kernel socket kill) is privilege-walled**: unprivileged attempts get
  `SOCK_DESTROY answers: Operation not permitted` — CAP_NET_ADMIN required. Do not build
  kill-based cleanup flows expecting it to work rootless, and treat it as a destructive action
  whenever it *is* available: it closes real sockets of real applications.
- Everything read-only above (`-t -l -s -i -e -o`, filters) works fine unprivileged for all
  sockets; only ownership-attributed data (`-p`) and mutation (`-K`) narrow down.
