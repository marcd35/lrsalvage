# Build and deploy the browser app

The [app release checklist](../release-app-0.1.md) owns the release go-ahead and
evidence. The [browser app workflow](../../.github/workflows/app-release.yml)
builds and checks one static artifact per run. Pull requests build the artifact
and run the verifier and Chromium product check without deployment credentials.
Preview and production deployments use the checked ZIP from their own run.
The CLI has its own release workflow and tag.

## Build locally

Install the pinned Rust toolchain, add the `wasm32-unknown-unknown` target, set
up the wasm C compiler described in [the env example](../../.env.example),
install the `wasm-bindgen-cli` version in [Cargo.lock](../../Cargo.lock), and use
Python 3.11 or later. From the intended checkout, run:

```sh
python scripts/build-browser-app.py --out target/app-static
```

Choose a new output directory for each build. The build records the app version,
embedded core version, commit, and checkout cleanliness in `build.json`. Use
`--tag app-0.1.0` from a clean checkout of that tag for the tagged artifact.

The builder runs `vault-practice` with the shared fixture crate and checks the
published folders through the native app scan. The ZIP and in-page practice
flow use the same generated files. The source bytes and photo credits are in
[the practice assets](../../crates/lrsalvage-app/practice/credits.txt).

To open a local candidate, serve the output with
`npx wrangler@4.166.0 pages dev target/app-static`. Visit the address it prints.
The Pages emulator resolves `/recovery` and applies the site's `_headers` file.

## Verify app pull requests

Review the credential-free **browser app** build and its artifact checks.
Run the product and CLI parity checks locally with `sh scripts/check.sh browser`. On Windows,
use Git's shell. The script lists its tool prerequisites and runs the same
shared synthetic cases as CI: the page's entry against the native one, the
review flow, the export flow held to the CLI on identical bytes, and the receipt
with its reports and clipboard diagnostics.

After building the static artifact, run the ZIP parity and browser practice
checks against that artifact:

```sh
python scripts/check-browser-artifact.py target/app-static
node scripts/drive-browser.mjs target/app-static --check-legacy-practice
```

The artifact verifier requires a build from a clean checkout. The practice check
opens the sample from the packaged guide, chooses legacy recovery at the
missing-index result, and saves to the same destination twice. The browser
supplies the destination handle at the picker boundary.

For an on-disk synthetic catalog, generate the cases into a fresh directory:

```sh
cargo run --locked -p lrsalvage-app --bin vault-app -- target/app-fixtures
```

Use the ten-photo `review` case. Find its `catalog` and `cache` paths in
`target/app-fixtures/native.json`. Both paths are relative to
`target/app-fixtures/review`. In the app, select the catalog's containing folder
and the separate cache. The review case includes a deliberately undecodable
preview. Keep generated catalogs in scratch or `target`.

## Writing a browser check

A browser check exports an `async (send) => numbers` function in
`scripts/check-<name>.mjs`. `send` is the DevTools call, and the driver prints
the returned counts. `scripts/browser-app.sh` lists and runs the checks based on
native fixtures. The packaged practice check runs directly against the staged
artifact as described above.

Iterate against a fixture directory rather than a rebuild, keeping that directory
at one path so the next session reuses it too:

```sh
sh scripts/browser-app.sh --work target/browser-work --only receipt
```

`--work` reuses a directory — the native run, the vaults and the CLI's own files
are reused when the requested fixture is present — and `--only` runs one phase. Both leave the wasm
build alone, because a page is only worth measuring against a module built from
the Rust in front of you: the build runs on every invocation, which is the
slowest step and the one this paragraph used to imply was skipped. Both leave the
directory in place on success, which is what turns a failing assertion into a
rerun instead of a twelve-minute rebuild. Where a check can, hold the page to the
CLI over one vault: `check-export.mjs` and `check-receipt.mjs` both compare the
files the page wrote with the CLI's own runs on the same bytes.

Two ways to run without a wasm C compiler. `--reuse-module` measures the phases
against `crates/lrsalvage-app/web/pkg` as it stands and prints which module it
reused; the frontend is served from the checkout either way, so a frontend-only
change is checked against the module the parent commit built — the same evidence
the previous section's checks report, and never evidence about Rust that changed.
Or run one phase directly, which needs no build and no fixture regeneration:

```sh
node scripts/drive-browser.mjs target/browser-work --check-review
```

Use `--attach <port>` to point the driver at a Chrome somebody started by hand.

Three facts about headless Chromium cost a debugging session each the first
time, and the platform does not say any of them out loud:

- `Browser.grantPermissions` with the legacy `clipboardReadWrite` /
  `clipboardSanitizedWrite` names is rejected as `Invalid parameters` on Chrome
  157. Ask with `Browser.setPermission` and the descriptor form instead:
  `{ name: 'clipboard-read', allowWithoutSanitization: true }`, and the same for
  `'clipboard-write'`.
- `navigator.clipboard.readText()` refuses an unfocused document with
  `NotAllowedError: Document is not focused`, and a headless tab is never focused.
  `Emulation.setFocusEmulationEnabled` plus `Page.bringToFront` is what makes a
  copy readable.
- `FileSystemDirectoryHandle.removeEntry` throws `NoModificationAllowedError`
  while a writable stream is open anywhere below it, so a test cannot delete a
  folder out from under in-flight writes. Fail the write instead: a
  `createWritable` that throws `QuotaExceededError` is the same observation from
  the other side.

No check can answer a native picker — the accepted folder is supplied as the value
a pick returns, which is the measurement `#149`'s *Testing Decisions* records.

## Verify the writer at release scale

Run the [5,000-file writer check](https://github.com/marcd35/lrsalvage/issues/171)
from the candidate's clean checkout in PowerShell with Node.js 22 or later:

```powershell
$candidate = 'https://your-preview.pages.dev/recovery'
node scripts/check-writer-scale.mjs $candidate target/writer-scale 'internal SSD, NTFS'
```

Pass the hosted HTTPS `/recovery` URL and an unused work directory on the local
destination drive. Describe the actual storage in the last argument. Set
`CHROME` if Chrome is installed outside its default locations. The command
defaults to 5,000 images; an optional final image count supports shorter
diagnostics, which do not satisfy the 5,000-file release check. It builds the
CLI reference and opens a foreground Chrome session. Follow the
terminal prompts to pick the catalog, separate preview cache and destination in
one tab. The command times the scan and save, then drives Stop and Continue.
Keep the Chrome tab visible during the run.

Generate one reproducible synthetic vault through the shared `Vault` builder.
Select all 5,000 images in the default mirrored layout. Give each image a
decodable, distinct JPEG payload and distribute the images across nested folders.
Use 4,000 previews around 28 KB and 1,000 around 417 KB, the two sizes referenced
by the [browser spike](../browser-spike.md#3-writing-payloads). Record the actual
size distribution and total payload bytes. Extract the same vault through the
CLI from the candidate commit with matching options and capture timestamps
disabled. Use the CLI output as the byte reference for the browser run.

Run one measured scan and one Stop/Continue extraction. Record scan duration from
clicking **Scan this catalog** until the review results are ready, before the
destination picker. Record extraction duration from **Save selected JPEGs** to
the last successful JPEG close. The extraction duration includes the controlled
Stop/Continue boundary; record the time from Stop to Continue separately. Record
the longest gap between successful JPEG closes as observed, including that
boundary. These are measurements, not thresholds.

After the page shows a positive saved count, hold all eight active JPEG streams
just before their real closes, then click **Stop** and release the holds. Verify
that only those paths commit after Stop and that the stopped receipt matches the
settled files on disk. Select **Continue saving** in the same tab and verify that
writers open only for the remaining paths. Track real writer opens by full
relative JPEG path across the run so a byte-identical rewrite fails the check.

After the run, enumerate the actual destination and compare the complete set of
relative JPEG paths and their SHA-256 hashes to the CLI. Require 5,000 saved
images, zero write failures, and zero wrong, missing, or extra JPEGs. Reconcile
the final receipt against the destination. Record the date, tested commit,
hosted URL, app and core versions, Windows and Chrome versions, destination
storage, fixture size, counts, correctness verdict, scan-to-review time,
save-to-final-close time, controlled stop pause and longest close gap in
`writer-scale-result.json` in the work directory. Link that result from the app
release checklist.

## Verify matching progress at release scale

[Matching progress](https://github.com/marcd35/lrsalvage/issues/185) has two
kinds of evidence, and they answer different questions. A **local Chromium run**
proves what the page's readout does — the range, the percentage, the estimate,
the completion frame, the boundary before result preparation, and Stop. It
does **not** prove that a screen reader announced the milestones, and a headless
browser is not the deployed page.

The controlled half is a gate: `sh scripts/browser-app.sh --only progress` — and
so `sh scripts/check.sh browser` — drives
`crates/lrsalvage-app/web/scan-progress.js` with made-up reports and reads the
accessible progress bar's name, value and maximum out of Chromium's
accessibility tree. Nothing in it is timed, so it says nothing about an
estimate.

The full half takes minutes and is release evidence. From the candidate's clean
checkout:

```sh
sh scripts/scan-progress-fixture.sh --work target/scan-progress-fixture
```

It builds the page's WASM at that checkout — with the compiler variables and the
order [Build locally](#build-locally) describes — composes the 5,000-image Writer
Scale vault when `--work` does not already hold one, and drives a whole scan and a
stopped scan through the page's own entry. Pass `--chrome <path>` when Chrome is
not in a default location; reusing `--work` skips the vault, which takes minutes
and never changes.

The command prints one JSON line and writes the run's progress events to
`target/scan-progress-trace.json` — or the path `SCAN_PROGRESS_TRACE` names, for a
run whose trace belongs somewhere else. Record the matching time, the number of
worker
updates the page received, the first estimate and how long after matching began
it appeared, the upward revisions of the displayed estimate, the distinct
milestones the live region was given, whether the full count was painted inside
an animation frame, and that the stopped run returned to source selection with no
queued update repainting the stop.

That trace can then be replayed without a browser — the page's own arithmetic
over the saved events:

```sh
node scripts/scan-progress-trace.mjs target/scan-progress-trace.json
```

A revision count near zero is the point: the estimator projects from average
throughput and refuses to guess while the recent rate disagrees with it, and the
replay is how that property is checked from a trace instead of from a two-minute
watch. `scripts/check-js.mjs` holds the same arithmetic to its four rules in
milliseconds, so a threshold that moves fails a gate rather than an estimate.

**The rest is not this run.** Two release checks stay open until they are done on
the deployed page, and neither is ticked by a local result:

- The same 5,000-image scan against the hosted `/recovery` page, because the
deployed URL, its cross-origin isolation and its headers are not the local
server's.
- A hands-on screen-reader pass on that page: the live region's announcements in
reading order, the bar's name and value at a milestone, and Stop from the
keyboard. The accessibility tree is evidence about the page, not about what was
announced.

## Configure Pages

Set up a [Cloudflare Pages Direct Upload project](https://developers.cloudflare.com/pages/get-started/direct-upload/)
with `main` as its production branch. Create GitHub deployment environments
`app-preview` and `app-production`. In each, set the variable
`CLOUDFLARE_PAGES_PROJECT` to the project name and set the secrets
`CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN`. The token needs
[Cloudflare Pages Edit access scoped to the account](https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/).
Use selected deployment branches and tags in GitHub. Allow only the protected
`main` branch to access `app-preview` and only the `app-0.1.0` tag to access
`app-production`. Keep the token in each deployment environment, since Pages
Edit applies across the account. Apply the repository's release approval
process before making the tag.

The release maintainer owns setup and the first preview dispatch. After the
candidate merges, dispatch the **browser app** workflow from trusted `main`.
It uploads to a preview branch named for the commit.
Record the hosted walkthrough and its URL on
[#172](https://github.com/marcd35/lrsalvage/issues/172), before the app release tag. A push of `app-0.1.0` takes the tagged production
path. The deployment job checks the configured project's production branch
before uploading.

The job summary records the verified HTTPS deployment URL and build commit.
Use that exact URL for release evidence. The automated HTTP check compares both
cross-origin isolation headers and compares deployed assets with the staged
site. It checks the JavaScript and WebAssembly content types. In Windows Chrome
and Edge, also check `window.isSecureContext && window.crossOriginIsolated` on the landing
page and the recovery page. Open each practice sample from the guide and compare
the result with the described outcome. Use a separate folder for the working
sample's JPEG export, then open the JPEGs and reconcile the receipt with disk.
Check the guide's instructions and any screenshots against that build. Record
the browser versions, commit, URL and actual results in the release evidence.

## Retain and redeploy the archive

Save the tagged workflow's **browser-app-static** artifact. Keep its versioned
ZIP and `SHA256SUMS` with the app release assets so they remain available
after the workflow artifact expires. The ZIP contains the full Pages output.
To restore a release, verify its checksum and extract it into a clean directory.
For a preview redeploy, use Wrangler's
[Direct Upload branch option](https://developers.cloudflare.com/pages/get-started/direct-upload/#deploy-your-assets)
with a branch other than the project's production branch. For production use the
release's approved workflow or the approved rollback to its original
deployment in Pages. Preserve `_headers` on every deployment. For another
static host, configure the same headers and map `/recovery` to `recovery.html`.
