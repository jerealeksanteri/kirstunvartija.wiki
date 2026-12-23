# Development

How changes are made in this repository. Setup and commands are on [Build and release](Build-and-Release#development); the tests on [Testing](Testing).

## Rules

1. **Documentation is updated in the same pull request as the feature.** That means the user guide [`docs/kayttoohje.md`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/docs/kayttoohje.md) (Finnish, for the treasurer) and this wiki in `docs/wiki/` (English, for developers). A pull request that changes behaviour, a message, a setting, a default or a file format without changing the docs is not finished. If nothing needs to change, say so in the pull request.
2. **A new user-facing message goes into the guide and into `MESSAGES`** in [`src/docs.test.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/docs.test.ts). See [User-facing messages](#user-facing-messages).
3. **No real data.** The repository is public. No real sales point numbers or names, IBANs, the merchant id, payers' names, amounts or screenshots from real files, anywhere: code, tests, fixtures, docs, issues, commit messages. Use the sales points 12345, 23456 and 34567, the customer "Testi Asiakas", the test IBAN `FI21 1234 5600 0007 85` and invented names such as "Esimerkkiyhdistys ry". When a real file must be examined, use the structure-only approach on [When formats change](When-Formats-Change#step-2-inspect-the-new-file-without-personal-data). The docs test rejects real-looking numbers in the guide and the wiki, but not in code or images, so look.
4. **No commit trailers.** Commit messages are plain sentences in the style of the history ("Add the voucher attachment download to the sales point cards"), without `feat:`-style prefixes and without trailers such as `Co-Authored-By:` or "Generated with …". Never override the commit author; it comes from the repository's git configuration.
5. **Checks pass at every commit:** `npm run typecheck && npm test && npm run build`, and the [Rust tests](Testing#the-database-bridge) when `src-tauri/` changes.
6. **Never start a release build on a computer with real data.** It opens the treasurer's database, and may move or change what is in it. See [Testing](Testing#checking-the-desktop-app).

## Pull requests

Work on a branch and open a pull request to `main`; CI runs the checks. The pull request template, `.github/pull_request_template.md`, asks for a short description and has a checklist with:

- "Käyttöohje ja wiki päivitetty (tai ei tarvetta)": the guide and the wiki are updated, or nothing needed updating;
- "Ei oikeaa dataa": no real data.

Larger features start with a design spec and an implementation plan in [`docs/superpowers/`](https://github.com/jerealeksanteri/kirstunvartija/tree/main/docs/superpowers) (in Finnish). The specs record the decisions and their reasons, for example why the app splits the year per row or why it does not copy anything from [Kitsas](Glossary#kitsas); read the relevant one before changing a rule.

## User-facing messages

Every block, warning, notice, field error and error toast is Finnish, short and says what to do next ("Lataa myyntipaikan … raportti, joka kattaa tämän päivän."), not just what went wrong. When you add or change one:

1. Write it in the module that decides it (domain messages in `src/domain/…`, UI-only messages in `src/ui/…`).
2. Explain it in the user guide's section "Viestit ja niiden korjaaminen": the text, what it means, and how to fix the situation.
3. Add a stable fragment of it to `MESSAGES` in `src/docs.test.ts`. Pick a part that does not vary (no names, dates or amounts), for example `'alkaa kesken tilitysjakson'`. The test fails until the guide contains the fragment.
4. If it blocks downloads, also update [Download gate](Download-Gate); if it concerns files, [Recognition rules](Recognition-Rules) or [Settlements and reconciliation](Settlements-and-Reconciliation).

The test cannot find messages you forgot to list, so step 3 is a rule, not a safety net.

## Code conventions

- **Domain and UI stay separate.** Rules go in `src/domain/` as pure functions with tests; `src/ui/` only renders ([Architecture](Architecture#domain-and-ui-are-separate)).
- **Money is integer cents.** Never add floats. Parse with `parseCents`, format with `formatCents` (screen) or `centsForClipboard` (copy).
- **Privacy.** File contents and results stay in memory. Nothing from Kirjanpito goes to the database, to `localStorage`, to disk (except files the user saves) or to the console. An error message never quotes stored data. The customer name and phone columns are never read into the model. Free text that may hold personal data is hidden from print (`.bk-private`).
- **Changes to stored data go through `store.update`** with a pure function from `src/domain/`. What must change together is one update ([Architecture](Architecture#data-and-storage)).
- **Questions go through `askConfirm`,** never the browser's `confirm`, `alert` or `prompt` ([why](Architecture#questions-to-the-user)).
- **Show, don't guess.** When the input is ambiguous or unknown, report it to the user and keep the money consistent (see [Download gate](Download-Gate)).
- **Byte fidelity.** Output files are cut from the original bytes, never re-serialised ([Byte-exact outputs](Byte-Exact-Outputs)).
- **TypeScript strict,** with `noUncheckedIndexedAccess`, `noUnusedLocals` and `verbatimModuleSyntax`.
- **UI:** reuse the existing classes in `src/styles/components.css` and the icons in the sprite in `index.html`; colours only from `tokens.css` (light and dark); check the layout at 390 px. Downloads and external links go through `services/platform.ts`, and a new external URL also needs the desktop's opener allow-list in `src-tauri/capabilities/default.json`.
- **Wiki links:** other pages as `Page-Name.md` or `Page-Name.md#heading-slug`, source code as absolute `https://github.com/jerealeksanteri/kirstunvartija/blob/main/<path>` URLs, images in `docs/wiki/images/` as `images/<name>.png`. Diagrams can be Mermaid code blocks. Link the first mention of a [Glossary](Glossary) term on each page to its entry. The docs test checks all of this.
