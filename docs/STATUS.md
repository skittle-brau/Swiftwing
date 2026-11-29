# Swiftwing: project status

Living handoff notes. **Update this file whenever work changes the state of the
project** (a PR opened or merged, a test round done, a decision made). Stable
context (architecture, conventions, decisions) lives in `CLAUDE.md`.

The repository is public: no hostnames, IPs, usernames or credentials here.

_Last updated: 2026-11-29_

## Where things stand

- Swiftwing is installed on the school's production server (Debian 13
  container) and in use for testing. Updates: `deploy/install-debian.sh`.
- Accounts, groups, global/group/personal templates, media folder view with
  purge, video and image blocks, tables, doctype choice and nightly database
  backups are all merged and deployed.
- Synergetic testing: round 1 done (findings in `CLAUDE.md`); round 2 pending.

## Open items (in order)

1. **Merge PR #12**, then run the install script once more. The server's copy
   predates the self-restart fix, so this run is what creates the nightly
   backup timer from #11. After this, one run per update is always enough.

   ```bash
   ssh root@<server> 'bash /opt/swiftwing/deploy/install-debian.sh && systemctl start swiftwing-backup && ls -l /var/lib/swiftwing/backups && systemctl list-timers swiftwing-backup'
   ```

   Expect one backup file and the next run at 04:00 Australia/Perth.
2. **Synergetic round 2**: steps in `docs/synergetic-tests/ROUND2.md`. When the
   `*.after2.html` files are committed, run
   `npm run synergetic-compare -- docs/synergetic-tests` and decide the stage 2
   rules (`SYNERGETIC_RULES` in `server/lib/exporter.js`).
3. **Podman deployment** (when the user says production is ready): plan and
   open questions in `docs/PODMAN-PLAN.md`.

### Smaller follow-ups offered but not requested

- Automatic purge of uploads older than two years (currently only labelled).
- Group management in the `swiftwing-user` CLI (web UI only today).
- Graceful shutdown (close the database on SIGTERM); SQLite recovers either way.

## Starting a new session

`CLAUDE.md` and this file are read at the start; a short first message is
enough, for example:

> Continue Swiftwing. Read docs/STATUS.md. Next: Synergetic round 2 — the
> `.after2.html` files are in docs/synergetic-tests.

If the session will give server commands, tell it the server's address (it
isn't stored in the repository).

## History

| PR | What it added |
|---|---|
| #1 | The editor: drag-and-drop blocks, TinyMCE, uploads to `YYYY/MM/Project`, juice CSS inlining, XHTML export, source view, copy/download |
| #2 | Image resizing/compression on upload (sharp); Debian/LXC install script |
| #3 | Login, lockout and rate limiting; shared templates; Video block |
| #4 | Rename to Swiftwing (names, cookie, storage keys, server layout with automatic migration) |
| #5 | Full-width (100%) layout; fixed-pixel two-column widths |
| #6 | Table block |
| #7 | Image Group, Image Card, Image + Text, Boxed Text blocks |
| #8 | Export doctype choice: HTML 4.01 (default), XHTML 1.0, HTML5 |
| #9 | Synergetic compatibility stage 1: option, test pack, compare tool |
| #10 | Media library folder tree and project/month/year purging |
| #11 | Global/group/personal templates, staff groups, template archives; nightly DB backups |
| #12 | Install script restarts itself when updated; `CLAUDE.md` and these handoff docs |
