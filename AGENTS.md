# AGENTS.md

## Cursor Cloud specific instructions

Nikto is a single Perl CLI web-server scanner (no web app, no build step, no DB server). The executable lives in `program/` and is run directly with `perl`.

### Runtime dependencies
The startup update script installs the only non-core Perl modules Nikto needs: `Net::SSLeay` (HTTPS scanning) and `JSON` (JSON report output), plus `perltidy` (linting). Everything else Nikto uses is core Perl. No package-manager bootstrap exists in-repo; the `Dockerfile` (Alpine `apk add perl perl-net-ssleay`) is the only dependency declaration.

### Run / test / lint (run from `program/`)
- Run a scan (the app): `perl nikto.pl -h http://<target>` — needs a target web server; for a local target use `python3 -m http.server <port>` then scan `http://localhost:<port>`.
- Non-interactive scan flags useful for automation: `-nointeractive -ask no` (avoids prompts and update submissions).
- Self-checks (no network/target needed): `perl nikto.pl -dbcheck` (validates databases), `perl nikto.pl -Version`, `perl nikto.pl -list-plugins`.
- Lint (from repo root): `perltidy -pro=devdocs/perltidyrc -st program/nikto.pl` (exit 0 = clean). There is no automated test suite (no `t/`, no CI test workflow).

### Gotchas
- `program/nikto.conf` is gitignored and auto-created from `program/nikto.conf.default` at runtime; do not commit it.
- A scan that finds issues exits non-zero; this is normal Nikto behavior, not a failure.
- Avoid `-update` in CI/cloud — it reaches out to cirt.net to fetch databases/plugins.
