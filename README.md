# lrsalvage

Recover JPEG previews that Lightroom Classic saved when the original photos are gone. Recovered previews are not the original RAW or JPEG files.

## Browser app

The browser app is for choosing and reviewing previews before saving. Open the official [Cloudflare Pages app](https://lrsalvage.pages.dev/).

Because the app uses a browser as its interface, it does not need a separate desktop app for each platform. The app has been exercised in Chrome and Edge on Windows. Some native folder-picker, keyboard, and accessibility checks remain unverified; macOS and Linux support is not claimed. See the [0.1.0 release checklist](docs/release-app-0.1.md) for the tested scope and remaining gaps.

The app reads your catalog and preview cache in the browser and keeps a working copy in local browser storage. Those files are not uploaded to a server. Recovered JPEGs are written only to the destination folder you choose.

![Choose a catalog, an indexed preview cache, or an older cache without an index.](crates/lrsalvage-app/web/guide/choose-folder.png)

![Review six synthetic sample previews before saving them.](docs/screenshots/review-sample.png)

## What can I recover?

Look for these names in the old drive or backup. `Previews.lrdata` is a folder; `previews.db` and `.lrprev` are files inside preview folders.

| What you find | Recovery available |
| --- | --- |
| `.lrcat` catalog, matching `Previews.lrdata`, and `previews.db` | Use the CLI or app. The catalog supplies photo names and metadata. |
| `Previews.lrdata` with `previews.db`, but the catalog is missing or damaged | Use the browser app's cache option. It can recover without the catalog; names are generated and catalog metadata is unavailable. |
| Older `.lrprev` files but no `previews.db` | Use the browser app's no-index option. It can save the largest complete JPEG from each usable file, with generated names and no catalog metadata. |

`previews.db` is the index that connects cached previews to catalog photos. If it is missing, check whether older `.lrprev` files remain. `Smart Previews.lrdata` is a different folder and is not the preview cache this tool reads. If none of these files or folders remain, there is nothing to recover.

If Lightroom can still open the catalog, choose **Catalog Settings → General → Show** to open its folder. If the catalog is missing or damaged, look for the preview folder in your backup instead.

## Which tool should I use?

For most people, start with the browser app. You can preview the JPEGs and choose which ones to save. It also supports recovery when the catalog is missing or damaged, or when only older `.lrprev` files remain and `previews.db` is missing.

| Choose | When… |
| --- | --- |
| Browser app | You want to review previews visually, save selected images, or recover without a usable catalog or preview index. |
| Command-line tool (CLI) | You want to process a batch, repeat runs with scripts, use structured reports, or work fully offline. |

When you have a usable catalog and its matching preview cache with `previews.db`, either tool can recover previews.

## Try a sample recovery

The browser app's sample has six synthetic previews. It does not open your local photos.

1. Open the Cloudflare Pages address above and choose **Try a sample**.
2. Review the six previews and leave checked the ones you want to save.
3. Choose **Save selected JPEGs**, pick a destination folder, then use **Show file list** in the completion receipt.

To practice the folder picker with files, download the **Working** sample ZIP from the app's sample section, extract it, and choose the folder containing `Practice.lrcat` and `Practice Previews.lrdata`.

## Use the CLI

For installation, a command-line walkthrough, compatibility, flags, output files, and safety details, see the [CLI guide](docs/cli-guide.md).

## What to expect

A preview is a compressed JPEG at the size Lightroom stored. This tool cannot recreate the original photo, restore detail that was never cached, or render Lightroom edits again. Lightroom does not need to be installed.

## More information

- [CLI guide](docs/cli-guide.md)
- [Version and feature comparison](docs/versions.md)
- [Lightroom format notes](docs/format-notes.md)
- [Contributing](CONTRIBUTING.md)
- [Browser app build and deployment](docs/agents/browser-app-deployment.md)

## Licence

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
