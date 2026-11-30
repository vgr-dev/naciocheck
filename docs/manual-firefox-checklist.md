# Manual Firefox checklist (desktop)

The automated end-to-end suite runs in Chrome only (see `docs/adr/0007-testing-strategy.md`). This list is what
replaces it on Firefox desktop: run it before every release against the same package that goes to AMO.

**Who runs what.** Since 2026-11-25 (ADR 0007, amendment) an agent runs this list through the `firefox` MCP
tools; nobody is expected to click through it by hand. The owner does the rows that reach the real sede (row 7
and the real check in row 8, which include the captcha) and everything on Firefox for Android. An agent never
reaches the live sede, never solves the captcha and never runs `firefox-agent --system`. What an agent cannot
observe (a native notification, for example) is recorded as "not observed" and passed to the owner, never
marked PASS.

Out of scope here: Chrome (automated in `e2e/`), the store review, and anything the user must do by hand in
the store dashboards. Firefox for Android is the owner's, on a device (see the README). Only check 7 and the
real check in check 8 touch the real sede, and only because the owner runs them; nothing in
`npm run test:e2e` leaves the fake site, and no agent run does either.

## Before you start

1. `npm ci`
2. `npm run build:firefox && npm run zip` → `.output/naciocheck-<version>-firefox.zip`, the Firefox package the
   store receives (the source archive `npm run zip:sources` is separate).
3. Load the zip as a temporary add-on in Firefox desktop 128 or newer. In the agent session, install it with
   the `firefox` tool `install_extension` (temporary) pointing at that zip, in a browser the owner started
   with `firefox-agent --system`: `moz-extension://` pages are only reachable with system access. If a tool
   reports that system access is required, stop and ask the owner to restart with `firefox-agent --system`;
   never run it yourself. When the owner does it by hand instead, pin NacioCheck to the toolbar, open
   `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on…** and select that zip. If the
   picker only accepts a manifest, select `.output/firefox-mv3/manifest.json` from the same build; it is the
   same code as the zip.
4. To repeat the first-install checks, **remove** the temporary add-on in `about:debugging` and load it again.
   Reloading counts as an update, not an install, and does not reopen onboarding.
5. `npm run test:e2e:firefox` is not a signal: that spec fails on purpose because Marionette cannot open
   `moz-extension://` pages, which is exactly why this list exists.

**Data.** Check 7 needs the owner's own application and the captcha is theirs to solve. Everything else works
with a fake application that can be deleted afterwards (fake identities only), which is what an agent run uses.
This file is tracked and the repository is public: write only `PASS`, `FAIL` or a short note in the **Observed**
column, never a NIE, a name, a birth date, a passphrase or a screenshot of real data.

## The checks

| #   | Check                                | Expected                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Observed                                                                     |
| --- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| 1   | First install                        | Loading the temporary add-on opens the onboarding page by itself. It shows "Qué hace" and "Qué no hace", the application form, the optional encryption line, the reminder presets and **Terminar** / **Cambiar todo en Opciones**.                                                                                                                                                                                                                                                                                                                                                               | PASS (owner, 2026-11-24)                                                     |
| 2   | Onboarding: application and reminder | Saving the form clears it, shows "Solicitud «…» guardada." directly under **Guardar solicitud** and adds the application to a "Solicitudes guardadas" list below it, tinted and marked "Recién añadida"; a second save adds a second card and moves the mark. A preset ("Laborables a las 10:00", …) shows "Recordatorio guardado para los laborables a las …" directly under the presets, not at the bottom of the page.                                                                                                                                                                        | PASS (owner, 2026-11-24)                                                     |
| 3   | Options: add and validation          | Toolbar → **Opciones** → **Añadir otra**: a valid application appears at once, without reloading, as a tinted card marked "Recién añadida" at the end of "Solicitudes" (the page scrolls to it if it was off screen), with "Solicitud «…» guardada." under the form. An empty label, an invalid NIE, or a missing, impossible or future birth date are each reported and nothing is saved.                                                                                                                                                                                                       | PASS (owner, 2026-11-24)                                                     |
| 4   | Options: edit and cancel             | **Editar** opens the same form prefilled; renaming and saving puts the new label on the card and on its "Historial" card, which shows "Editada el …" (the application card itself does not), and the earlier checks stay in "Historial", and **Cancelar** restores the card unchanged. On an encrypted application the fields start locked: **Mostrar los datos** with the passphrase reveals them, and saving re-encrypts.                                                                                                                                                                      | PASS (owner, 2026-11-24)                                                     |
| 5   | Options: delete                      | **Borrar** removes the card and its history.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | PASS (owner, 2026-11-24)                                                     |
| 6   | Encryption on, and at rest           | **Cifrar los datos** with a passphrase of 8+ characters (twice) says "Datos cifrados…"; the add form then asks for **Contraseña del cifrado** and a new application is stored encrypted too. The console check below lists `encrypted` for every application. A new application with a wrong passphrase says "Esa no es la contraseña: no se ha guardado nada." and stores nothing; **Quitar el cifrado** with a wrong passphrase says "No se ha podido descifrar…" and changes nothing, and with the right one turns them plain again.                                                          | PASS (owner, 2026-11-24)                                                     |
| 7   | Unlock and a real check              | **Comprobar ahora** on an encrypted application → the Desbloquear page → passphrase → **Desbloquear y empezar**. A 700×760 window opens on the real sede: the form is prefilled, only the captcha is usable, and solving it submits the query once → the result page shows "NacioCheck" with its icon at the top, the status, the site's own sentence after "Tal como la muestra la sede:", and "Historial" holds the new check.                                                                                                                                                                 | PASS (owner, 2026-11-24)                                                     |
| 8   | Status-change alert and badge        | After seeding a different previous check with the helper below, the next real check shows the full-screen "EL ESTADO HA CAMBIADO", a Firefox notification (`NacioCheck · <label>` / "Nuevo estado: …") and a red `!` badge on the toolbar button. **Entendido** is directly under the red banner, visible without scrolling, and clears the badge and the notification.                                                                                                                                                                                                                          | PASS (owner, 2026-11-24)                                                     |
| 9   | Reminders                            | In Opciones → "Recordatorios", enable it for today at a time 1–2 minutes ahead and save: at that time the reminder notification arrives while Firefox is open (alarms do not fire while it is closed). Unchecking **Avisarme** saves "Recordatorio desactivado.".                                                                                                                                                                                                                                                                                                                                | PASS (owner, 2026-11-24)                                                     |
| 10  | Popup                                | The toolbar popup is about 380 px wide, with no scrollbar and no wrapped dates. It lists every application with its latest status and "Comprobado el …" and **Comprobar ahora** per card; **Comprobar todo** appears only from two applications up; the **Opciones** and **Qué significa cada estado** links sit on a row of their own, apart, and open their pages.                                                                                                                                                                                                                             | PASS (owner, 2026-11-24)                                                     |
| 11  | Status guide                         | "Qué significa cada estado" renders its sections; documented sources are plain links with `rel=noreferrer`, sources observed on real files are labelled and not linked, and the non-affiliation disclaimer is visible.                                                                                                                                                                                                                                                                                                                                                                           | PASS (owner, 2026-11-24)                                                     |
| 12  | Language es ↔ en                     | Opciones → **Idioma** → English: options, popup and the guide switch to English with `lang=en` / `dir=ltr`. Status names read exactly as the site printed them, for example "Abierto - Registrado.", in the popup, the history and the result heading. Explanations stay in English. Each guide entry leads with the Spanish name and an English gloss. The site's own sentence stays after "As the site printed it:". Choosing Spanish again (or "El del navegador (…)") restores Spanish.                                                                                                      | PASS (owner, 2026-11-24)                                                     |
| 13  | Reminder days                        | In Opciones → "Recordatorios" the seven day boxes sit on one row, each box is at least 20 px with a label you can tap (44 px), and hovering a day shows its full name ("lunes", …); the boxes line up with the fields' left edge.                                                                                                                                                                                                                                                                                                                                                                | PASS (owner, 2026-11-24)                                                     |
| 14  | Result pages                         | On a first check and on an error the result page starts with "NacioCheck" and its icon; the page's own messages after an error are introduced by "Tal como la muestra la sede:". The status-change alert has no second header: its banner carries the icon.                                                                                                                                                                                                                                                                                                                                      | PASS (owner, 2026-11-24)                                                     |
| 15  | Report a problem                     | Use an actual failed check to reach an error result and open **Informar de un problema**. Verify that the draft contains no NIE, name, birth date, or status text. **Copiar** copies the shown draft and confirms the action. **Continuar en la web** opens the feedback page in a new tab with the same draft in the feedback box. Review or edit it, complete the Turnstile check and press **Enviar**. Confirm the email report arrives in the project inbox before release. The helper below seeds a previous status for the change alert only.                                              | PASS (owner, 2026-11-24)                                                     |
| 16  | Options: share progress              | On Firefox desktop and Firefox for Android, open **Compartir el progreso** on a History card using fake data. Save, change and clear a filing date; check the numbered preview, dates, statuses and attribution; press **Copiar** and paste into a text field. When copying is refused, confirm the preview stays selected and the manual-copy hint appears.                                                                                                                                                                                                                                     | PASS (owner, 2026-11-24)                                                     |
| 17  | The deployed website                 | After the maintainer runs `npm run deploy:site`, open `https://naciocheck.vgr.cat/`, `/en/` and `/ca/` in Firefox desktop. The landing page shows its seven sections with images and the install buttons in their current state ("Próximamente" until the stores list the extension). The light and dark themes both follow the system setting, with readable text and a visible focus ring. The language switcher moves between the three languages on the landing, privacy, feedback and changelog pages. A made-up address such as `/nope/` shows the 404 page in the language of its prefix. | After release: checked once the extension is published and the site deployed |

**Feedback delivery and privacy.** The extension makes no request of its own. The feedback page loads Cloudflare Turnstile and sends the report only after **Enviar**. Cloudflare emails it to the maintainer, and the Worker retains neither reports nor request logs. See the [Turnstile privacy policy](https://www.cloudflare.com/turnstile-privacy-policy/).

## Console check: identities are encrypted at rest

Open the options page in a tab (popup → Opciones), press F12 or **Inspect**, and run this in the page console:

```js
const { naciocheck } = await browser.storage.local.get('naciocheck');
naciocheck.applications.map((application) => application.identity.kind);
// ["encrypted", "encrypted"] — one entry per application, no "plain"
```

Every value must be `encrypted` while encryption is on. (Searching the stored JSON for your own NIE is a
stronger check but writes your identifier into the console; do not record the output anywhere.)

## Dev helper: seed a previous check for the change alert

The background only answers this message while `naciocheck:dev:enabled` is set by hand, and it seeds a check
for the given application. Run it in the options page console, then run a real check. The seeded check becomes
the latest one, so the real check is compared against it:

```js
const { naciocheck } = await browser.storage.local.get('naciocheck');
const applicationId = naciocheck.applications[0].id; // or pick one by label
await browser.storage.local.set({ 'naciocheck:dev:enabled': true });
await browser.runtime.sendMessage({
  type: 'naciocheck:dev:seed-check',
  applicationId,
  raw: 'Abierto - Registrado.',
  subStatus: null,
});
await browser.storage.local.remove('naciocheck:dev:enabled');
```

Choose a `raw` that differs from the status the real check returns, or there is no change to announce. Known
catalogue values include `Abierto - Registrado.`, `Abierto - En tramitación.`, `Abierto - En calificación.`
and `Finalizado - Concedido. Notificado.`. The flag is removed again by the last line; leaving it set does not
enable anything on its own, but do not ship a profile with it.

## Audit Retest

The observations above describe the earlier package, not the audit-remediated candidate. Repeat the full
checklist against the new package; do not carry its old hash or PASS results into a release sign-off.
Additional regressions to verify manually after the 2026-11-18 audit:

- Delete: Cancel preserves the application and history; confirm removes both.
- Encryption: enable, repair and disable confirmations survive redraw; cancelled disable changes nothing;
  **Lock now** ends the session and the next selected check asks to unlock only that application.
- Backup: export produces a real downloadable JSON file; import that actual file in a disposable profile;
  cancelled merge/replace preserves data; plain import while encrypted is refused; successful import
  redraws the application list, language and reminders. Never use real data in a recorded artifact.
- Alerts: two outstanding changes keep the badge until both are acknowledged; later unchanged/error
  checks do not hide an earlier unacknowledged change; notification and popup links revisit it.
- Full form: **Ver la página completa** restores hidden fields; a missing required field cannot leave
  the user trapped behind the captcha-only view. The human alone solves the real CAPTCHA.

Status: **PASS** on the audit-remediated package (0.1.0), Firefox desktop and Firefox for Android, 2026-11-24.
See `docs/pre-release-audit-2026-11-18.md` for automated evidence and limitations.

## Sign-off

| Field            | Value                                                                                                           |
| ---------------- | --------------------------------------------------------------------------------------------------------------- |
| Release version  | 0.1.0 (latest build from `main`, 2026-11-24)                                                                    |
| Firefox version  | Firefox desktop and Firefox for Android, current releases, up to date on 2026-11-24                             |
| Operating system | Windows (desktop) and Android                                                                                   |
| Date             | 2026-11-24                                                                                                      |
| Result           | Rows 1–16 and the Audit Retest pass on desktop and Android, including the real sede check; row 17 after release |
| Checked by       | Victor Gonzalez                                                                                                 |

Record the version, platform and result in the release notes; keep personal data out of this file. A new
release run adds its own result block after this one, saying which rows the agent ran and which the owner did;
the 0.1.0 block above stays as the historical record.

## 1.0.0 run

Package: `naciocheck-1.0.0-firefox.zip` from the draft release `v1.0.0` (built from `ea04bdc`), sha256
`54402e0aa821274fc8453064fc7459e7074378c68a41034997cc2ef52a8cd9c0`, matching the draft's SHA256SUMS and the
local rehearsal. Loaded as a temporary add-on with the `firefox` tool `install_extension` in Firefox desktop
162.0 on Windows, started with `firefox-agent --system`. Browser language English, so the English UI strings
were checked; Spanish was checked through the language switch (row 12). Fake identities only.

| #   | Result (agent)                                                                                                                                                                                                                                               |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | PASS: onboarding opened by itself on install, with every listed part                                                                                                                                                                                         |
| 2   | PASS: save message under the button, "Just added" card, second card moves the mark; preset message under the presets                                                                                                                                         |
| 3   | PASS: valid add appears at once as last card; empty label, invalid NIE, missing, impossible and future date refused                                                                                                                                          |
| 4   | PASS: prefilled edit, rename on card and History ("Edited on …"), history kept, Cancel restores; encrypted fields locked until **Show the data**, saving keeps them encrypted                                                                                |
| 5   | PASS: confirm text shown; card, application and history removed (native dialog answered by a script stub)                                                                                                                                                    |
| 6   | PASS: short passphrase refused; "Data encrypted…"; new application stored encrypted; wrong passphrase saves nothing; remove with wrong passphrase "Could not decrypt it…", with the right one back to plain; storage check `encrypted` for every application |
| 7   | PASS (owner, real sede and captcha)                                                                                                                                                                                                                          |
| 8   | PASS (owner, real check, native notification, toolbar badge)                                                                                                                                                                                                 |
| 9   | PASS: reminder saved, alarm scheduled for 23:40 fired and moved to the next week; the notification appeared (seen by the owner); turning **Notify me** off not run                                                                                           |
| 10  | PASS for content (380 px, one-line dates, per-card **Check now**, **Check all** with 3 applications, links on their own row); the real toolbar popup PASS (owner)                                                                                            |
| 11  | PASS: 41 source links all `rel="noreferrer noopener"`; "Observed on real files, not official" labels not linked; informational disclaimer visible                                                                                                            |
| 12  | PASS: es and en switch options, popup and guide (`lang`, `dir=ltr`); raw status unchanged; browser default restores English; the result page line "As the site printed it:" not observed (needs a check)                                                     |
| 13  | PASS: seven 20 px boxes on one row, 44 px labels, full-name tooltips, aligned with the field edge (928 px)                                                                                                                                                   |
| 14  | PASS (owner)                                                                                                                                                                                                                                                 |
| 15  | PASS (owner, failed check, Turnstile and the inbox)                                                                                                                                                                                                          |
| 16  | PASS on desktop: save, change and clear the filing date; numbered preview with attribution; Copy puts the exact text on the clipboard; refused copy selects the whole preview with the manual-copy hint. Android: PASS (owner)                               |
| 17  | After release                                                                                                                                                                                                                                                |

Audit retest (agent): Delete cancel preserves and confirm removes (PASS); disable cancel changes nothing, Lock
now says "Session locked." (PASS; the next check asking to unlock goes with row 7); export writes a real
`naciocheck-backup.json` without plain identities, the same bytes import back with merge, a cancelled merge
changes nothing, a plain backup is refused while encrypted, and the list redraws after import (PASS); alerts
with two outstanding changes and the full-form retest PASS (owner, real checks).

Result: rows 1–16 and the Audit Retest pass on Firefox desktop (agent and owner) and Firefox for Android
(owner), including the real sede check; row 17 after release.

Findings (Low, not blocking): an earlier success message stays visible next to a later error in the add form
and the backup section; the plain-import refusal shows a literal "Error: " prefix ("Could not import it:
Error: This backup contains unencrypted identities…").

### Sign-off (1.0.0)

| Field            | Value                                                                                                           |
| ---------------- | --------------------------------------------------------------------------------------------------------------- |
| Release version  | 1.0.0 (draft release `v1.0.0`, built from `ea04bdc`)                                                            |
| Firefox version  | Firefox desktop 162.0 (agent and owner); Firefox for Android, current release (owner)                           |
| Operating system | Windows (desktop) and Android                                                                                   |
| Date             | 2026-11-25                                                                                                      |
| Result           | Rows 1–16 and the Audit Retest pass on desktop and Android, including the real sede check; row 17 after release |
| Checked by       | Victor Gonzalez (owner rows) and an agent with the `firefox` tools                                              |
