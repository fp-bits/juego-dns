# Mess With DNS

The source for [Mess With DNS](https://messwithdns.net).

### Developing

If you want to run it and poke around, here are some instructions that are
probably missing some important steps:

1. Install powerdns and `entr` (`apt install pdns-server pdns-backend-sqlite3 sqlite3 entr` on Debian/Ubuntu, `brew install pdns entr` on Homebrew). On
   Debian/Ubuntu the package auto-enables a systemd `pdns.service` on port 53 — disable it with
   `sudo systemctl disable --now pdns.service`, since `run.sh` starts its own PowerDNS instance on port 5454 with the dev config under `pdns/conf_dev`.
2. `cd api && go mod download`
3. `cd frontend && npm install` (npm will block esbuild's postinstall script the first time; run `npm install-scripts approve esbuild` to allow it — without it, esbuild's native binary never gets installed)
4. Download the IP-to-ASN data the server needs for its "who owns this IP" lookups (only fetched automatically by the Dockerfile, not shipped in the repo):
   ```
   wget -q https://iptoasn.com/data/ip2asn-v4.tsv.gz -O ip2asn-v4.tsv.gz && gunzip -f ip2asn-v4.tsv.gz
   wget -q https://iptoasn.com/data/ip2asn-v6.tsv.gz -O ip2asn-v6.tsv.gz && gunzip -f ip2asn-v6.tsv.gz
   ```
5. Run `bash run.sh` from a real terminal (not a non-interactive/backgrounded shell — it uses `entr -r` to watch files and rebuild, which needs a TTY)
6. Open it locally at http://localhost:8080
7. Query the local DNS server with `dig @localhost -p 5354 pear5.messwithdns.com` (replace `pear5` with the domain name that you get when logging in)

### Disclaimers

Probably won't be very actively maintained. I have kept the site up for 3 years
so far though and I plan to keep it running.
