# Releasing app 0.1

The [release tracker](https://github.com/marcd35/lrsalvage/issues/166)
owns the slice order. [ADR 0012](adr/0012-two-release-lines.md) owns the
release decisions. Use this checklist to record the evidence and execute
the release. For each completed box, record the date, tested commit and
the result or a link to it.

The [browser deployment runbook](agents/browser-app-deployment.md) covers the
Pages project, deployment workflow and versioned static archive.

The app release adds a versioned static page that takes a Lightroom
Classic catalog folder and preview cache through scan, review, JPEG export
and receipt. It preserves the [recovery contract](adr/0010-what-0-2-promises.md)
and the independent core release line.

Planning baseline on 2026-11-20 was `eb3af3e`. The browser filesystem
backend and entry and scan had landed. The release evidence below is
pending.

## Before the tag

- [ ] Close the tracker’s implementation slices against
      [the app acceptance spec](https://github.com/marcd35/lrsalvage/issues/117)
      and its dated corrections. Record the accepted candidate commit.
- [ ] Close [#191](https://github.com/marcd35/lrsalvage/issues/191) and
      [#192](https://github.com/marcd35/lrsalvage/issues/192) before tagging, and
      run the hosted walks below on a candidate that carries them: the first
      changes which folder the app suggests and how a destination is refused, the
      second changes the review and export surfaces the maintainer's recovery
      reads.
- [ ] Run the applicable gates in [scripts/check.sh](../scripts/check.sh)
      on that commit. Record the output parity gate required by ADR 0012 D12
      for the actual browser writer and CLI.
- [ ] Close [#186](https://github.com/marcd35/lrsalvage/issues/186) before tagging.
      On the accepted candidate, run the native and browser comparison and the
      existing catalog-backed CLI parity gate, then record the tested commit and
      results. [The app spec](../specs/app.md#recover-from-preview-cache) is the
      one home for what that comparison covers. The real-vault catalog-backed
      walkthrough below remains its own release check.
- [ ] The release maintainer builds the static candidate from trusted `main`
      and deploys it to Cloudflare Pages over HTTPS. Record the build commit
      and preview URL on [#172](https://github.com/marcd35/lrsalvage/issues/172).
      Verify cross-origin isolation, the app and core versions on the page and
      receipt, all practice cases — including the cache-only one, whose receipt is
      reconciled against the saved files — and the guide and screenshots.
- [ ] Record the [synthetic writer result](https://github.com/marcd35/lrsalvage/issues/171).
      Follow the [release-scale writer protocol](agents/browser-app-deployment.md#verify-the-writer-at-release-scale)
      and link the dated result for the tested candidate.
      Record scan-to-review and save-to-final-close timings as evidence only;
      elapsed time has no pass/fail threshold. Correctness, disk reconciliation,
      visible progress, safe stop and continuation, and CLI parity gate this item.
- [ ] Record the [deployed browser and accessibility results](https://github.com/marcd35/lrsalvage/issues/172).
      Exercise the actual folder pickers in Windows Chrome and Edge.
      Review the [app 0.1.0 accessibility statement](app-0.1-accessibility.md)
      for observed and unchecked criteria.
      Limit the support claim to the combinations that passed.
- [ ] Record the [matching progress evidence](https://github.com/marcd35/lrsalvage/issues/185)
      on the same candidate, following
      [the release-scale progress protocol](agents/browser-app-deployment.md#verify-matching-progress-at-release-scale).
      The local Chromium run and the accessible progress bar it reads are one
      result. The hosted 5,000-image scan and the hands-on screen-reader pass are
      two more: record each on its own, and never as implied by the local one.
- [ ] Record the [maintainer recovery result](https://github.com/marcd35/lrsalvage/issues/173)
      on the same deployed candidate, using the pre-alpha catalog and preview
      cache on the maintainer's test laptop. In a supported Windows browser,
      scan and review the full default eligible selection, then save it to a
      fresh destination with the default small-preview setting. Stop after some
      outputs are saved while other batch items remain pending. Let in-flight
      writes settle, reconcile the partial receipt with disk, and continue in the
      same tab.

      Find the recovery folder from the receipt and reconcile final counts and
      paths with disk. The fresh destination should yield one saved output per
      selected preview, zero already recovered, zero final failures, and no
      missing or duplicate outputs. Count scan exclusions separately. Choose
      samples that cover every available preview size, orientation, and source
      folder; a sample may cover more than one of those categories. Each sample
      must open, show the expected photo without visible corruption, and be
      useful at its recovered preview size. These are previews, not
      original-quality replacements. Confirm the receipt lists its reports and
      offers the verification report. Record transient failures and successful
      retries; a transient failure that is retried successfully is not a final
      failure.

      Record the candidate commit and URL, app and core versions, Windows and
      browser versions, scan and write counts, timings, and failures. Compare
      scan-to-first-visible-thumbnail time with the diagnostic first-thumbnail
      time, which starts at page load. Check that the gallery scrolls, opens
      previews, accepts selection changes, and proceeds to saving reliably;
      restore the default selection before saving. File follow-up tuning for
      slow but usable behavior. Timings are evidence, with no separate numeric
      threshold for this gate. The diagnostic longest write gap includes the
      deliberate stop and continuation pause.

      Use **Copy diagnostics**, check that the copied text contains no private
      paths, filenames, or catalog content, and share it in the issue comment
      with the aggregate result. Keep the receipt's CSV reports and manifest on
      the test machine. Fix and rerun a failing recovery before release. Limit
      public claims to the tested recovery and environment.

### Maintainer waiver — 2026-11-29

The [#172 closeout comment](https://github.com/marcd35/lrsalvage/issues/172#issuecomment-7262710739)
is the evidence record for the remaining deployed-browser and writer checks.
#172 remains closed. The maintainer waived the remaining test runs; checks not
covered by the observations below remain **waived and unverified**.

- **#171 writer:** The uninterrupted 5,000-image export matched the CLI in
  300.2 seconds. The 5,000-image Stop/Continue run saved 4,999 of 5,000 with
  one write failure; a 500-image Stop/Continue retry passed. The writer runs did
  not record scan-to-review time. The 5,000-image Stop/Continue correctness
  criteria and scan-to-review timing therefore remain **unverified**. No rerun
  is required under the maintainer's waiver.
- **#172 browser and accessibility:** Retain each observation's original
  preview, browser, and input scope. Any remaining browser-picker, keyboard,
  screen-reader, zoom, contrast, or support-combination checks are **waived and
  unverified** as recorded in the closeout comment. Do not infer a broader pass
  from the issue's closure.

Keep the corresponding checklist boxes open: this records the waiver and
evidence without converting unverified checks into passes. The waiver is an
input to the explicit release decision below.

### Accepted #173 release assumption — 2026-11-29

For this 0.1.0 release decision, the maintainer accepts the app as working and
accepts the remaining #173 evidence gaps. This is an explicit release assumption,
not a verified deployed recovery and not a pass of #173's acceptance criteria.

The [recorded rehearsal](https://github.com/marcd35/lrsalvage/issues/173#issuecomment-7181288519)
was local, on commit `ec8355b70006ad201eeb5dce43cc76a9394b9202`, not on the
deployed release candidate. Its first attempt reported 131 write failures out
of 342; after Lightroom was closed, a second run wrote all 342 and confirmed
them on disk. Nine samples were opened, while the full set was not reviewed;
the cause of the first attempt's failures was not isolated. Stop, settle and
continue, deployed-candidate recovery, and gallery usability remain unverified.
The #173 checklist item above stays open. No #173 rerun is requested for this
release decision, and its closure does not change the evidence status.

## Tag

- [x] 2026-11-29 — The maintainer gave the release go-ahead for
      `6721ffc1d80dc534509e030be577d8ab975675ca`. The pushed `app-0.1.0` tag
      peels to that exact commit. The tag-triggered [browser app workflow](https://github.com/marcd35/lrsalvage/actions/runs/46329684581)
      completed its build and production deployment successfully. The Core
      release workflow only triggers on `v*`; this app tag did not publish a
      Core crate.

## After deployment

- [x] 2026-11-29 — Production is at [https://lrsalvage.pages.dev/](https://lrsalvage.pages.dev/).
      The tag workflow's [deployment-specific URL](https://6a1a8445.lrsalvage.pages.dev/)
      serves the same build. Workflow run
      [46329684581](https://github.com/marcd35/lrsalvage/actions/runs/46329684581)
      deployed commit `6721ffc1d80dc534509e030be577d8ab975675ca` with app
      **0.1.0**, core **0.4.0**, and a clean tagged build. Its verifier returned
      HTTP 200 for `/` and `/recovery`, checked COOP `same-origin` and COEP
      `require-corp`, and matched the deployed assets to the tagged static
      archive.
- [x] 2026-11-29 — A headless Windows Chrome **158.0.8127.37** practice
      recovery passed against the downloaded and checksum-verified tagged site
      archive, whose assets the deployment verifier matched to production.
      `node scripts/drive-browser.mjs target/app-release-0.1.0-46329684581/site
      --check-legacy-practice` reported two usable, one invalid and one
      unsupported preview container. It saved two JPEGs, confirmed both on disk,
      and the repeat recovery skipped both existing JPEGs with zero failures.
      The destination directory handle was supplied at the picker boundary;
      this run does not verify the native folder dialog or add to #172's browser
      evidence. No #171, #172 or #173 release check was rerun.
- [x] 2026-11-29 — The versioned static archive and `SHA256SUMS` are attached
      to the [app 0.1.0 release](https://github.com/marcd35/lrsalvage/releases/tag/app-0.1.0).
      The workflow artifact was `browser-app-static` (artifact
      [15337236940](https://github.com/marcd35/lrsalvage/actions/runs/46329684581)),
      whose ZIP SHA-256 is
      `44824751724c2e731edef08fc3ba7090cad5c55b6f8223fe9cb4a0882c480458`.
      The release assets retain the ZIP and checksum beyond the workflow
      artifact's retention period.
- [x] 2026-11-29 — Public support wording is limited to Windows Chrome and Edge
      having been exercised. The remaining #171 5,000-image Stop/Continue
      correctness evidence and the #172 browser-picker, keyboard, and
      accessibility checks remain **waived and unverified**; #172 remains
      closed. The maintainer accepts the remaining #173 deployed pre-alpha
      recovery gap as a release assumption, not a verified pass; the #173 box
      above remains open. macOS and Linux support and WCAG conformance are not
      claimed. These records preserve, rather than upgrade, the earlier evidence
      scopes.
- [x] 2026-11-29 — Posted the production URL, deployed commit, retained artifact,
      practice-recovery result and scoped support claims in the [#166 tracker
      comment](https://github.com/marcd35/lrsalvage/issues/166#issuecomment-7265669543).
      Keep #166 open as the release evidence trail. The `app-0.1.0` milestone
      remains open with parent issues #117 and #68; their status and membership
      were not changed as part of this release.
