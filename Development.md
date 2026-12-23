# Development

How changes are made in this repository. Setup and commands are on [Build and release](Build-and-Release#development); the tests on [Testing](Testing).

## Rules

1. **Documentation is updated in the same pull request as the feature.** That means the user guides for the treasurer, [`docs/kayttoohje.md`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/docs/kayttoohje.md) (Finnish) and [`docs/user-guide.md`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/docs/user-guide.md) (English), and this wiki in `docs/wiki/` (English, for developers). A pull request that changes behaviour, a message, a setting, a default or a file format without changing the docs is not finished. If nothing needs to change, say so in the pull request.
2. **A new user-facing message goes into both text files, both guides and, as a pair, into `MESSAGES`** in [`src/docs.test.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/docs.test.ts). See [User-facing messages](#user-facing-messages).
3. **No real data.** The repository is public. No real sales point numbers or names, IBANs, the merchant id, payers' names, amounts or screenshots from real files, anywhere: code, tests, fixtures, docs, issues, commit messages. Use the sales points 12345, 23456 and 34567, the customer "Testi Asiakas", the test IBAN `FI21 1234 5600 0007 85` and invented names such as "Esimerkkiyhdistys ry". When a real file must be examined, use the structure-only approach on [When formats change](When-Formats-Change#step-2-inspect-the-new-file-without-personal-data). The docs test rejects real-looking numbers in the guide and the wiki, but not in code or images, so look.
4. **No commit trailers.** Commit messages are plain sentences in the style of the history ("Add the voucher attachment download to the sales point cards"), without `feat:`-style prefixes and without trailers such as `Co-Authored-By:` or "Generated with …". Never override the commit author; it comes from the repository's git configuration.
5. **Checks pass at every commit:** `npm run typecheck && npm test && npm run build`, and the [Rust tests](Testing#the-database-bridge) when `src-tauri/` changes.
6. **Never start a release build on a computer with real data.** It opens the treasurer's database, and may move or change what is in it. See [Testing](Testing#checking-the-desktop-app).

## Pull requests

Work on a branch and open a pull request to `main`; CI runs the checks. The pull request template, `.github/pull_request_template.md`, asks for a short description and has a checklist with:

- both guides and the wiki are updated, or nothing needed updating;
- new messages are in both languages;
- no real data;
- the checks pass, and the commits have no trailers.

Larger features start with a design spec and an implementation plan in [`docs/superpowers/`](https://github.com/jerealeksanteri/kirstunvartija/tree/main/docs/superpowers) (in Finnish). The specs record the decisions and their reasons, for example why the app splits the year per row or why it does not copy anything from [Kitsas](Glossary#kitsas); read the relevant one before changing a rule.

## User-facing messages

Every block, warning, notice, field error and error toast is short and says what to do next ("Lataa myyntipaikan … raportti, joka kattaa tämän päivän."), not just what went wrong.

The app's texts are in Finnish and in English, in `src/texts/fi/` and `src/texts/en/`, one file per area.

- Write a new text in both files and read it as `texts.<area>.<name>` (`import { texts } from '../texts'`).
- Read it when it is used, never at module level, where the language is not yet chosen.
- A text with changing values is a function of strings and counts; format amounts, dates and lists before the call.
- Never compare, key or look up by a text.

The tests in `src/texts/` check that both languages have the same texts with the same values, that no text is empty or left as the Finnish one, that no Finnish is left in the English texts or in the code, that no text is read while a module loads, and that the text files are imported only through `src/texts/index.ts`. A name that is the same in both languages goes on the list in `texts.test.ts`.

When you add or change a message:

1. Write it in both text files.
2. Explain it in both user guides, in the chapters "Viestit ja niiden korjaaminen" and "Messages and how to fix them": the text, what it means, and how to fix the situation. The guides must keep the same headings in the same order.
3. Add a pair of stable fragments of it to `MESSAGES` in `src/docs.test.ts`, first in Finnish and then in English. Pick parts that do not vary (no names, dates or amounts), for example `['alkaa kesken tilitysjakson', 'starts in the middle of a settlement period']`. The test fails until each guide contains the fragment in its language.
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
