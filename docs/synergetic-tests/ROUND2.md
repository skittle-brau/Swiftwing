# Synergetic test round 2

Round 1 showed that Synergetic usually keeps uploaded HTML exactly, but one file
came back rewritten by Internet Explorer's engine (MSHTML): Outlook conditional
comments removed, tags upper-cased, the doctype dropped. Round 2 checks whether
that rewrite happens on the route staff actually use **once something is edited
in Synergetic's visual view**, and how the result looks when sent.

## Steps (about 10 minutes)

Do this for **`10-swiftwing-export-html4.html`**, then for
**`07-comments-and-outlook.html`**:

1. In Synergetic, open the **Notifications Layout** tab and use **Load HTML** to
   upload the file.
2. Switch to the **visual / design view**. Click into some text, type one
   character, then delete it.
3. **Save** the notification. Close it, open it again.
4. Switch to the **code view**, copy everything, and save it next to the
   original as:
   - `10-swiftwing-export-html4.after2.html`
   - `07-comments-and-outlook.after2.html`
5. Send yourself a **test email** from the saved notification for file 10. Look
   at it in **Outlook desktop** and on **a phone**; screenshot anything that looks
   wrong. If you can, also send file 07: in Outlook, line T7.2 should appear and
   T7.3 should not; everywhere else, the reverse.

## Hand back

Commit the two `.after2.html` files (and any screenshots, e.g. as
`docs/synergetic-tests/round2-outlook.png`) to `docs/synergetic-tests/`, then in
a session run:

```bash
npm run synergetic-compare -- docs/synergetic-tests/10-swiftwing-export-html4.html docs/synergetic-tests/10-swiftwing-export-html4.after2.html
npm run synergetic-compare -- docs/synergetic-tests/07-comments-and-outlook.html docs/synergetic-tests/07-comments-and-outlook.after2.html
```

## What happens next

- **Content rewritten** → stage 2 rules in `SYNERGETIC_RULES`
  (`server/lib/exporter.js`), applied when *Synergetic compatibility* is ticked:
  most likely remove Outlook conditional comments ourselves and make sure the
  layout doesn't depend on them, so the preview matches what is sent.
- **Unchanged** → no rewrite rules needed; Swiftwing's ASCII-only output already
  handles the Load HTML character-set problem.
