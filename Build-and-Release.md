# Build and release

## Development

Requirements: Node.js 22.13 or newer (the tests use `node:sqlite`; `engines` in `package.json`; CI uses 24). The desktop app also needs [Rust](https://rustup.rs) and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) for your operating system.

```sh
npm install
npm run dev            # preview in the browser with hot reload at http://localhost:5173
npm run desktop:dev    # desktop app with hot reload (starts the dev server itself)
npm test               # unit tests (see Testing)
npm run typecheck      # tsc --noEmit
npm run build          # typecheck + web build into dist/
npm run desktop:build  # desktop installer for this OS into src-tauri/target/release/bundle/
npm run help:fixtures  # invented files for the guide's screenshots (see Testing)
```

- The dev server uses port 5173 with `strictPort`, because the desktop dev window loads exactly `http://localhost:5173` (`devUrl` in `tauri.conf.json`). If another worktree's server already holds the port, run a second one with `npx vite --port 5174 --strictPort` for the browser, but stop the other before `npm run desktop:dev`.
- The web build (`dist/`) is a static site with relative paths (`base: './'`) and works from any folder or sub-path. It does not work when opened from disk (`file://`), because browsers block ES modules there.
- The desktop app is the same build inside Tauri; `npm run desktop:build` runs `npm run build` first. See [Architecture](Architecture#tauri-shell-and-platform-differences) for what differs.
- The browser is only a preview for development: it has no database, and the data disappears with the tab ([Architecture](Architecture#the-browser)).
- `npm run desktop:dev` uses its own database, `kirstunvartija-dev.db`, but in the same folder as the installed app, and the web view's storage may be shared with it. To check the desktop app on a computer with real data, isolate it first ([Testing](Testing#checking-the-desktop-app)).
- `marked` and `tsx` are pinned to exact versions in `package.json`; update them on purpose, not by a range.

## The app icon

[`src-tauri/app-icon.svg`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src-tauri/app-icon.svg) is the only drawing of the icon, a chest that keeps watch. The header mark and the tab icon are made from it at runtime, on the chosen accent colour ([`src/ui/app-icon.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/app-icon.ts)). The desktop icons are always blue. After changing the drawing, make them again:

```sh
npx tauri icon src-tauri/app-icon.svg -o <temporary folder>
# Windows: without the margin that macOS expects, so that the eyes can be seen at 16 px
sed 's/viewBox="0 0 1024 1024"/viewBox="100 100 824 824"/' src-tauri/app-icon.svg > <temporary folder>/windows.svg
npx tauri icon <temporary folder>/windows.svg -o <temporary folder>/windows
# macOS 26: without the images of 32 px and less, which it would shrink onto a grey plate
iconutil -c iconset -o <temporary folder>/mac.iconset <temporary folder>/icon.icns
rm <temporary folder>/mac.iconset/icon_16x16.png <temporary folder>/mac.iconset/icon_16x16@2x.png <temporary folder>/mac.iconset/icon_32x32.png
iconutil -c icns -o <temporary folder>/icon.icns <temporary folder>/mac.iconset
```

Copy `icon.ico` from the second folder, and the other four files that `bundle.icon` in `tauri.conf.json` lists from the first one, into `src-tauri/icons/`; the command also makes files for stores and phones, which the app does not use. A test checks that the folder has exactly the listed files, and that the drawing has the colour and the frame that `app-icon.ts` replaces. The guide's screenshots show the header mark, so retake them too ([Testing](Testing#help-fixtures-and-the-guides-screenshots)).

## Versioning

The version lives in **one place**: `version` in [`package.json`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/package.json). `tauri.conf.json` reads it (`"version": "../package.json"`), `Cargo.toml` has a placeholder `0.0.0`, and the app imports it as `APP_VERSION` and shows it at the top of the user guide ("Kirstunvartija, versio 1.3.0"). A test checks that `APP_VERSION` equals `package.json`.

A suggested convention (semantic versioning): `patch` for fixes, `minor` for new features or a changed file format the app now handles, `major` for changes that need the user to act or that cannot be undone (2.0.0 moved the data into a database).

**The schema only grows.** Every release may meet a database written by any earlier one, so a schema change is a new entry in `MIGRATIONS` and a released entry is never edited ([Architecture](Architecture#the-schema)). There is no way back: an older version refuses a newer database with `Tiedot on tallennettu uudemmalla versiolla. Päivitä sovellus.`

## Releasing

```sh
npm version patch        # or minor / major: bumps package.json, commits and tags vX.Y.Z
git push --follow-tags   # the tag starts the Release workflow
```

[`release.yml`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/.github/workflows/release.yml) runs on a `v*` tag:

1. **Test** (Ubuntu): `npm ci`, typecheck, tests, the Rust tests of the database bridge, and a check that the tag equals `v` + the `package.json` version. A tag made by hand that does not match fails here; always tag with `npm version`.
2. **Draft**: [`scripts/draft-release.sh`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/scripts/draft-release.sh) creates one draft release named "Kirstunvartija vX.Y.Z", or uses the draft that already has the tag, and passes its id to the next jobs. It is made before the builds, because builds that finish at the same moment would each create a draft of their own. It stops when the release is already published or when several drafts have the tag. The release notes are in [`.github/release-notes.md`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/.github/release-notes.md): in Finnish the update instructions, the download table and the first-launch warnings, and last a short section `In English` with what is new, the same download table and the same warnings. Update both parts for every release.
3. **Build**, three jobs in parallel (`fail-fast: false`), each with `tauri-apps/tauri-action`:
   - macOS: a universal app (Apple Silicon and Intel) on the `macos-15-intel` runner, because the arm64 pool is often short of capacity;
   - Linux on `ubuntu-22.04` (an older glibc, so the AppImage and `.deb` run on more distributions), also `.rpm`;
   - Windows: `-setup.exe` and `.msi`.

   All of them upload to the draft.
4. **Publish** (only for tags): once all builds succeed, the draft is made public as the latest release.

Running the workflow by hand (Actions → Release → Run workflow) builds a draft only, for testing; nothing is published. The draft gets the tag name `test-vX.Y.Z`, so it never meets the draft or the release of the version itself. To test an update, raise the version on the branch first with `npm version X.Y.Z --no-git-tag-version`; when that version is released, tag it with `npm version X.Y.Z --allow-same-version` instead of `minor` or `patch`. Delete test drafts afterwards.

### Unsigned builds

The apps are not signed with paid certificates. macOS uses an ad-hoc signature (`"signingIdentity": "-"`), Windows and Linux are unsigned. So the first launch warns, and the release notes (in both languages), the README and both user guides tell users what to do:

- **macOS:** open once, dismiss the warning, then System Settings → Privacy & Security → Open Anyway. If macOS says the app is damaged: `xattr -cr "/Applications/Kirstunvartija.app"`.
- **Windows:** in SmartScreen, More info → Run anyway.
- **Linux:** make the AppImage executable (`chmod +x`), or install the `.deb` / `.rpm`.

If these texts change, change them in all these places.

### Values that must not change

Installed copies depend on three values in `tauri.conf.json`. Tests in `src/docs.test.ts` pin them.

- **`identifier`** (`io.github.jerealeksanteri.mobilepay-helper`) names the folder of the database and the web view's storage, where the data of versions before 2.0.0 is. A new identifier would start with empty data.
- **`bundle.windows.wix.upgradeCode`** tells the `.msi` which installed app it replaces. The value is the one MobilePay Helper 1.2.0 was published with; without it Tauri would derive a new one from `productName`.
- **`bundle.linux`** lists `mobile-pay-helper`, the package name of MobilePay Helper 1.2.0. Both packages install the same `/usr/bin/mobilepay-helper`, so the new one has to replace the old.

The `-setup.exe`, the `.dmg` and the AppImage do not replace MobilePay Helper 1.2.0, so both apps stay on the computer until the user removes the old one. The Windows uninstaller offers to delete the app's data, and the two apps share the folder. That is why the user guides and the release notes warn about it.

## Publishing the wiki

The wiki's source is [`docs/wiki/`](https://github.com/jerealeksanteri/kirstunvartija/tree/main/docs/wiki) in the repository; the GitHub wiki is only its published copy. Page names are the file names (`File-Formats.md` becomes the page File-Formats), `Home.md` is the front page and `_Sidebar.md` the sidebar. Edits made in the browser are overwritten by the next publish.

The workflow `.github/workflows/wiki.yml` publishes it:

- **Triggers:** a push to `main` that changes `docs/wiki/**` (or the publishing script or the workflow itself), and a manual run (`workflow_dispatch`).
- **Permissions:** `contents: write`; one run at a time (concurrency group `wiki`).
- **Steps:**
  1. Check out the repository and clone the wiki repository `<repo>.wiki.git` with the token below.
  2. Copy `docs/wiki/` over it with `rsync --delete`, keeping the wiki's `.git`. Pages that no longer exist in the source are deleted.
  3. Remove `.md` from relative page links with `scripts/wiki-links.sh`: `](Settings)` becomes `](Settings)` and `](Settings#defaults)` becomes `](Settings#defaults)`. Absolute `http(s)://` links, `images/…` and `mailto:` are left alone. This is why the source links pages as `Page-Name.md`: the links then work both when browsing `docs/wiki/` in the repository and in the wiki.
  4. If anything changed, commit as `github-actions[bot]` with the message `Publish wiki from <commit sha>` and push. If nothing changed, nothing is committed.

The workflow uses no third-party actions for publishing. The wiki was initialised once by hand (GitHub needs a first page before `<repo>.wiki.git` exists).

After the first publish, or after a change to the publishing, check the wiki: the warning on Home, the sidebar, links between pages including anchors, links to the source code, and images.

### The token and the `WIKI_TOKEN` fallback

The workflow pushes with `${{ secrets.WIKI_TOKEN || github.token }}`: the secret if it exists, otherwise the workflow's own `GITHUB_TOKEN` with `contents: write`. Whether `GITHUB_TOKEN` may push to the wiki repository is checked on the first publish. If the push is refused (an authentication or 403 error in the push step), create the secret:

1. On GitHub, open your account's Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
2. Name it (for example "kirstunvartija wiki"), choose an expiry, and set the resource owner to the repository's owner.
3. Repository access: Only select repositories → `kirstunvartija`.
4. Permissions → Repository permissions → Contents: Read and write. Nothing else is needed.
5. Generate the token and copy it.
6. In the repository: Settings → Secrets and variables → Actions → New repository secret, name `WIKI_TOKEN`, paste the token.
7. Re-run the workflow: Actions → the wiki workflow → Run workflow.

If the push is still refused with a fine-grained token, create a classic token (Personal access tokens → Tokens (classic)) with the `repo` scope instead and save it under the same name.

The token expires; note the date, and renew the secret before it does. When it has expired, publishing fails until a new token is saved under the same name.

## Continuous integration

[`ci.yml`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/.github/workflows/ci.yml) has two jobs on every push to `main` and every pull request, with read-only permissions: `npm ci`, typecheck, tests and the web build, and the Rust tests of the database bridge. A newer run for the same branch cancels the older one.
