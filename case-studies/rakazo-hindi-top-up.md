# Case Study: elie222/rakazo - Hindi Top-Up (Routine Editor Batch) - Issue #24

_Status as of 12 December 2026, verified against the GitHub record. Counts change as rakazo adds features; the linked sources are authoritative. Corrections to this case are logged in [CORRECTIONS.md](../CORRECTIONS.md)._

## Repository
[elie222/rakazo](https://github.com/elie222/rakazo), tracked in this repository by [issue #24](https://github.com/ecogetaway/oss-language-inclusion/issues/24)

## Contribution Type
Translation batch (upstream pull request pending review, per issue #24 step 5)

## Language
Hindi (`hi`), rakazo web catalogue

## Batch Claimed
Routine editor: `apps/web/src/pages/RoutineEditor.tsx`, entries whose only source reference is that file. Shared entries (for example `Active` and `Back`) were left to their other batches, to avoid double-claiming.

## Recount at Batch Start
Issue #24 measured `main` on 2026-10-19 at 1,182 strings with 397 empty `msgstr`. Re-counted at rakazo commit `926710a09b30a6c1f83029da88dfe06656b031f2` (2026-10-19), file `apps/web/src/locales/hi/messages.po`:

- Strings: 1,199
- Translated: 797
- Empty `msgstr`: 402
- Empty and sole-source to RoutineEditor.tsx: 33 (matches the issue table)

## Batch Translation

| English | Hindi |
| --- | --- |
| Add trigger | ट्रिगर जोड़ें |
| Advanced... | उन्नत... |
| Available after the routine is saved | रूटीन सहेजे जाने के बाद उपलब्ध |
| Coming soon | जल्द आ रहा है |
| Create Routine | रूटीन बनाएं |
| Git event | Git इवेंट |
| header | हेडर |
| key | कुंजी |
| Linear issue | Linear इश्यू |
| Message event | संदेश इवेंट |
| Name this routine | इस रूटीन को नाम दें |
| No trigger | कोई ट्रिगर नहीं |
| On a schedule | शेड्यूल पर |
| PagerDuty incident | PagerDuty घटना |
| Paused | रोका गया |
| POST to | इस पर POST करें |
| Remove Git event | Git इवेंट हटाएं |
| Remove message trigger | संदेश ट्रिगर हटाएं |
| Remove schedule | शेड्यूल हटाएं |
| Remove webhook | वेबहुक हटाएं |
| Rotate key | कुंजी बदलें |
| Run at | चलाने का समय |
| Runs when this bot receives a verified message from this provider. | जब इस बॉट को इस प्रोवाइडर से सत्यापित संदेश मिले, तब चलता है। |
| Saved. Rotate to reveal. | सहेजा गया। देखने के लिए कुंजी बदलें। |
| Sentry alert | Sentry अलर्ट |
| Slack message | Slack संदेश |
| Slack not enabled | Slack चालू नहीं है |
| Teams message | Teams संदेश |
| Teams not enabled | Teams चालू नहीं है |
| Test run | परीक्षण रन |
| Webhook | वेबहुक |
| What should this routine do each time it runs? | हर बार चलने पर इस रूटीन को क्या करना चाहिए? |
| When a webhook fires | जब कोई वेबहुक चलता है |

Style notes, following issue #24 and the existing catalogue:

- Glossary terms used as specified: bot (बॉट), message (संदेश), trigger (ट्रिगर), webhook (वेबहुक), routine (रूटीन, already settled in the file).
- Imperatives use the anusvara form (बनाएं, हटाएं, जोड़ें), per the issue glossary, even where the existing file mixes forms.
- No string in this batch contains a placeholder, tag, or ICU plural, so there was nothing to preserve; placeholder parity was still checked mechanically (see below).
- `key` and `POST to` were translated from their use in `RoutineEditor.tsx` (the webhook card labels), not in isolation.

The same 33 changes as a patch against the 2026-10-19 catalogue are in [`rakazo-hi-routine-editor-batch.patch`](./rakazo-hi-routine-editor-batch.patch). It edits only `apps/web/src/locales/hi/messages.po` `msgstr` lines; no generated catalogue files are included.

## Checks Run on the Patch

- Placeholder parity per changed entry: pass (no placeholders in this batch).
- Re-parse of the patched catalogue: 33 changed entries, empty `msgstr` total drops from 402 to 369, sole-source RoutineEditor empty count drops to 0.
- `git apply --check` against a pristine copy of the 2026-10-19 catalogue: pass, and the applied result matches the patched file byte for byte.
- This repository's scanner: `i18n-security-lint --strict` on the patched catalogue: PASS (exit 0).

The upstream compile step in issue #24 (`pnpm --filter @rakazo/web intl:compile` in rakazo) was not run here, because the patch targets the superseded 2026-10-19 catalogue path described next.

## Current Upstream State (Verified 2026-12-12)

The batch above is now historical. On rakazo `main` at commit `2d3f49116c103efb94793f9d84818b403588fbd0` (2026-12-11):

- The catalogue has moved to `packages/i18n/locales/hi/messages.po` (one shared Lingui catalogue for web and mobile, commit `137f88055`, 2026-11-10).
- It holds 3,331 strings and 0 empty `msgstr`. The 48 entries whose Hindi equals the English source are units, URLs, proper names, key names, or placeholder-only strings.
- The remaining web strings were translated upstream in [PR #3919](https://github.com/elie222/rakazo/pull/3919) ("Translate every web string that still showed in English", merged 2026-11-07) and [PR #4120](https://github.com/elie222/rakazo/pull/4120) ("Translate new web strings", merged 2026-11-10).

So the patch in this folder must not be applied to current `main` as-is. Its value is the reviewable batch work and the recount method: re-count your batch when you start, because the catalogue moved and closed (for Hindi web) between the issue measurement and now.

## Why This Matters
Issue #24 is scoped as claimable batches with a glossary and a second-reader step, which is exactly the review structure that one-shot translation dumps lack. The rakazo record also shows the drift risk named in the issue: between measurement on 2026-10-19 and verification on 2026-12-12 the catalogue path, size, and empty count all changed, and the work was completed upstream in the interval. A batch claimed against a stale count would have duplicated merged work.

## Source
[github.com/ecogetaway/oss-language-inclusion/issues/24](https://github.com/ecogetaway/oss-language-inclusion/issues/24)
