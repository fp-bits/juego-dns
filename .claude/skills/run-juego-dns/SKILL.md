---
name: run-juego-dns
description: Install dependencies and launch "Mess With DNS" (juego-dns) locally — PowerDNS, Go API, Vue/esbuild frontend. Use when asked to run, start, or test this app on a fresh machine.
---

# Running juego-dns (Mess With DNS) locally

The README (`bash run.sh`) assumes an interactive TTY because it uses
`entr -r` to watch files and auto-rebuild. That fails non-interactively
with `entr: unable to get terminal attributes, use '-n' to run
non-interactively`. For a one-shot run (no live-reload needed), start
each component directly instead of going through `run.sh`.

## One-time system setup

```bash
sudo apt-get update
sudo apt-get install -y pdns-server pdns-backend-sqlite3 sqlite3 entr
# The package installs/enables a systemd pdns.service on port 53 by
# default — disable it, the dev config below uses its own port (5454)
# and its own sqlite file, so leaving the system service running is
# just a stray daemon, not an actual conflict risk.
sudo systemctl disable --now pdns.service
```

Go and Node must already be installed (checked via `which go node npm`).

## Dependencies

```bash
cd api && go mod download
cd ../frontend && npm install
# esbuild's postinstall is blocked by npm's allowScripts gate; approve it
# once so the real esbuild binary (not just the JS shim) gets installed:
npm install-scripts approve esbuild
```

## Data file the app needs but isn't in the repo

The Go server reads `ip2asn-v4.tsv` / `ip2asn-v6.tsv` from the repo
root (used for the "who owns this IP" lookup in the request streamer).
The Dockerfile fetches these at image-build time; for a local run, grab
them once into the repo root:

```bash
cd ~/juego-dns
wget -q https://iptoasn.com/data/ip2asn-v4.tsv.gz -O ip2asn-v4.tsv.gz && gunzip -f ip2asn-v4.tsv.gz
wget -q https://iptoasn.com/data/ip2asn-v6.tsv.gz -O ip2asn-v6.tsv.gz && gunzip -f ip2asn-v6.tsv.gz
```

Without this, the API server logs `error creating logger: could not
read ranges: open ./ip2asn-v4.tsv: no such file or directory` and exits.

## Launching (no live-reload, run once)

```bash
# 1. PowerDNS, using the repo's dev config (port 5454, sqlite backend)
cd ~/juego-dns/pdns/conf_dev
rm -f ./pdns.controlsocket
nohup pdns_server --config-dir=. > /tmp/pdns.log 2>&1 &
disown

# 2. Frontend bundle (one-shot build, skip the --watch/entr loop)
cd ~/juego-dns/frontend
npx esbuild script.js --sourcemap --bundle --outfile=bundle.js --loader:.html=text
npx tailwindcss -o css/tailwind-small.min.css

# 3. Go API + webserver (serves the frontend too, on :8080)
cd ~/juego-dns/api && go build
cd ~/juego-dns
export REQUEST_DB_FILENAME=requests-dev.sqlite
export USER_DB_FILENAME=users-dev.sqlite
export HASH_KEY=CgfCQb/b1yLf251DsG9Zo8CN5h6UKP268QZPxR6ddDw=
export BLOCK_KEY=psYea0IVC59V3kbfMYgWI7AlUmioiNsv9Em1GqksEEE=
export DEV=true
nohup ./api/mess-with-dns 5354 > /tmp/mess-api.log 2>&1 &
disown
```

(The `HASH_KEY`/`BLOCK_KEY` values above are the same dev-only
placeholders `run.sh` hardcodes — fine for local use, never use them
in production.)

## Verifying it's up

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/   # -> 200
dig @localhost -p 5354 messwithdns.com +short                      # -> an IP
```

Open http://localhost:8080 in a browser to use the UI.

A one-time `error deleting old records: unable to open database file:
out of memory (14)` in the API log at startup is a benign failure of
the startup cleanup job on a fresh/empty sqlite file — the server
keeps running and serving traffic fine after it.

## If you actually want live-reload while developing

Run `bash run.sh` instead, but inside a real TTY (e.g. a local
terminal or `tmux`), not through a backgrounded/non-interactive
shell — `entr` needs one.
