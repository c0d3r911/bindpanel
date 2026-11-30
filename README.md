# BindPanel

## More on https://gitlab.cydefend.pro/guvanch/bindpanel

A lightweight management panel for ISC BIND9 written in Go. It runs on top of a
working named: it reads named.conf, discovers zone files, edits records, keeps
the SOA serial up to date and asks named to reload the zone and send NOTIFY to
the secondary servers.

The MVP covers exactly what everyday DNS work needs:

- automatic zone discovery from named.conf with nested includes, plus zones
  created through the panel itself;
- creating and deleting zones completely from the web interface: the panel
  writes the zone file, loads the zone into the running named through
  `rndc addzone` and remembers it, named stores runtime zones in its own .nzf
  file so they survive restarts. named.conf is never edited by the panel;
- reading and editing A, AAAA, CNAME, MX, TXT, NS, SRV, CAA, PTR, DNAME
  records directly in the zone file while untouched lines keep their original
  formatting and comments byte for byte;
- the SOA serial is bumped automatically on every save, YYYYMMDDNN date
  serials and plain numeric serials are both supported;
- validation before every write: the panel re-parses the file and, when
  installed, runs named-checkzone, a failed check cancels the write;
- reload and notify through the system rndc, with buttons per zone;
- local users with the admin, operator and viewer roles, TOTP two factor
  authentication with a QR code, 2FA reset by an administrator and offline
  recovery from the terminal with `-reset-totp` and `-reset-password`;
- an audit trail of every action, mirrored to /var/log/bindpanel with size
  based rotation;
- BIND statistics over statistics-channels: queries, QPS with a sparkline,
  query types, response codes, memory and per zone counters (the counters
  need a single `zone-statistics full;` line in named.conf, the panel only
  reads the channel);
- a pure HTML, CSS and JS interface in the Cloudflare dashboard style: dark
  and light themes, Russian and English with instant switching, no build
  tools and no external libraries. The assets are embedded in the binary and
  served gzipped, the whole interface is about 30 KB on the wire;
- state is kept in memory with atomic JSON snapshots, no SQL and no external
  databases of any kind.

What the MVP deliberately does not do: edit named.conf (the single exception
asked from the operator is the one time `allow-new-zones yes;` line that
enables `rndc addzone`, the panel never writes the file itself), edit
secondary zone files (they belong to the primary), LDAP, git sync.

## Quick start

```bash
make build
./bindpanel -data ./data -listen 127.0.0.1:8080
```

First sign in: admin / admin, the panel asks for a password change right away.
The named.conf path is auto detected: /etc/bind/named.conf on Debian and
Ubuntu, /etc/named.conf on RHEL, Rocky and Alma, it can be changed in
Settings.

To let the panel create and delete zones without any console work, add one
line to the options block of named.conf once and apply it:

```
options {
    allow-new-zones yes;
};
```

```bash
rndc reconfig
```

This is the only named.conf edit the panel asks for. Everything else, zone
creation and deletion included, is done by the panel itself through rndc.

## Documentation

- [docs/INSTALL.md](https://gitlab.cydefend.pro/guvanch/bindpanel/-/wikis/Installation-and-startup): build, install, permissions, systemd.
- [docs/ADMIN.md](https://gitlab.cydefend.pro/guvanch/bindpanel/-/wikis/Configuration-and-administration): settings, zones, serial, roles, TOTP,
  operations and troubleshooting.

Russian versions: [README_RU.md](https://gitlab.cydefend.pro/guvanch/bindpanel/-/blob/main/README_RU.md),
[docs/INSTALL_RU.md](https://gitlab.cydefend.pro/guvanch/bindpanel/-/wikis/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA),
[docs/ADMIN_RU.md](https://gitlab.cydefend.pro/guvanch/bindpanel/-/wikis/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%B8-%D0%B0%D0%B4%D0%BC%D0%B8%D0%BD%D0%B8%D1%81%D1%82%D1%80%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5).

## Requirements

- Linux with a working ISC BIND9 (tested on Debian 12/13, Ubuntu 22.04/24.04,
  RHEL 9, Rocky 9, Alma 9, it should run on any distribution with named);
- Go 1.27+ only for building, the resulting binary is self contained;
- optional: named-checkzone from bind-utils (RHEL) or bind9-utils (Debian)
  for pre write zone validation, and a reachable rndc for reload and notify.

## How it works

- The panel never writes named.conf, it only reads it.
- Zone files on disk are the source of truth. The panel keeps no copy of the
  records, the index is rebuilt from the files on every request with a cache
  keyed by modification time.
- Writes are atomic: a temporary file in the same directory, fsync, rename,
  original mode and ownership are preserved.
- Mutations are serialized per zone, concurrent edit conflicts are detected
  through the record row identity.
- rndc is called as an external utility, a zone reload makes named send
  NOTIFY to the secondary servers, a dedicated Notify button forces it.

License: MIT, see LICENSE. No ISC BIND9 code is used, the repository
https://github.com/isc-projects/bind9 serves only as a format reference.
