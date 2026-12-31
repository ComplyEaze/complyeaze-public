# Evidence for indexed privacy and product-boundary claims

Initial check on 2026-09-30. Bridge and Pack rows were re-checked on
2026-12-29. Each row is a
claim now made on an indexed complyeaze.com page, with the wording it was
narrowed to and the source that supports it. If a source stops saying this, the
page wording must change.

| Page copy (packages/public-content/src/complyeaze.routes.json) | Source | What the source says |
| --- | --- | --- |
| Home: "Your GST password" / "is not captured by Pack."; "Its public source lists no capture of credentials, OTPs, CAPTCHAs, cookies or session tokens" | github.com/ComplyEaze/pack `README.md`, "V0 is intentionally narrow" (commit ce386610162cbb202774cb710ef0dd562c4d8e94) | "no GST Portal credential, OTP, CAPTCHA, cookie, or session-token capture" |
| Home: "Pack ... uploads no GST documents"; Products/Pack: "no GST document upload" | same | "no GST document upload in the local-download workflow" |
| Products/Pack: "no extension analytics or telemetry"; "No ComplyEaze account" | same | "no extension analytics or telemetry"; "no ComplyEaze, Axal, or Pack login" |
| Home: "Tools work on pasted rows inside the browser tab and need no file upload"; Products/Tools: "No account or file upload is required, and pasted rows are not intentionally sent to ComplyEaze" | github.com/lamemustafa/complyeaze-tools `README.md` and `docs/privacy-local-first.md` (commit 726ec6e7ddf9fda1c38f221be6c950fafc330876) | "Files are processed in your browser. No account or file upload is required."; "Tool files are not intentionally sent to ComplyEaze by these tools." |
| Products and home, Bridge signing and posting defaults | [Released Bridge 0.9.0 README](https://github.com/ComplyEaze/bridge/tree/mcp-v0.9.0#trust-at-a-glance), commit `78ee901db438dc1590a28d002793d309dae547d7`, lines 22 and 78 | Package unsigned. Posting starts disabled on a new install. Updates can preserve the setting. |
| Home and Products, local port, forwarding, provider visibility and redaction | Same release, lines 74–75 and [redaction details](https://github.com/ComplyEaze/bridge/blob/78ee901db438dc1590a28d002793d309dae547d7/docs/security-and-privacy.md#L97-L106) | The Tally transport accepts loopback. Forwarding can send traffic elsewhere. Claude’s provider receives what Claude reads. Masking starts off. Only one mode applies at a time. Amounts, GSTIN and PAN remain visible, so a shortened party name may still be identifiable. |
| Pack beta, monthly single-period summaries, GSTR-1 e-invoice details when available | [Store scope](https://github.com/ComplyEaze/pack/blob/ce386610162cbb202774cb710ef0dd562c4d8e94/docs/chrome-web-store/listing.md), lines 45–49 and 89–90, and [readiness](https://github.com/ComplyEaze/pack/blob/ce386610162cbb202774cb710ef0dd562c4d8e94/docs/PUBLICATION_READINESS.md), lines 45–55 | Summary PDFs for GSTR-3B, GSTR-1 and auto-drafted GSTR-2B. Optional GSTR-1 e-invoice Excel. This scope does not establish completion of live gates or the exact source of the Store build. |
| Products, “Track client work” | [Axal public description](../../packages/public-content/src/axal.routes.json), home summary and audience | Firm workflow and client follow-up. This describes the product, without claiming current availability. |
| Pack, “Check Chrome Downloads for the file and its location before retrying” | [Pack confirmation display](https://github.com/ComplyEaze/pack/blob/ce386610162cbb202774cb710ef0dd562c4d8e94/src/entrypoints/popup/presentation-state.ts) and [signed-in browser tab](https://github.com/ComplyEaze/pack/blob/ce386610162cbb202774cb710ef0dd562c4d8e94/README.md) | A finished run can lack browser save confirmation. Checking Downloads is manual guidance. The user signs in to the portal. |
| Products, “TallyPrime connector for Claude Desktop” | [Bridge README](https://github.com/ComplyEaze/bridge/blob/78ee901db438dc1590a28d002793d309dae547d7/README.md#L9-L15), lines 9–15 | Claude Desktop asks for TallyPrime data over a local port. The provider sees what Claude reads. |
| Home and Products, asking Claude about TallyPrime and preparing voucher files | Bridge 0.9.0 README, sections “Ask it things like” and “Tools in release 0.9.0” | Trial balance, ageing and ledger movement reads. The build tool prepares import XML. |
| Products, approvals and local receipts | Bridge 0.9.0 README, lines 76–78, 182–193 | The approval window can cover an entire batch. There is no undo. Tool receipts are local. |
| /privacy/: "Visiting this website" | `.github/workflows/pages-deploy.yml` (GitHub Pages deploy of `apps/complyeaze/dist`); response headers 2026-09-30 (served by Cloudflare, Cloudflare bot-detection script injected); layout has no analytics code | request metadata and security signals are processed by GitHub Pages and Cloudflare |
| Home and Products: Pack, Tools, ComplyEaze Bridge and this website are open source under Apache 2.0 | GitHub license API for each repository | `Apache-2.0` for pack, complyeaze-tools, bridge |

## Wording deliberately removed

- "your GST password never reaches us", "Sent to ComplyEaze: Nothing", "sends nothing to ComplyEaze", "Nothing is uploaded", "no telemetry" and
  "nothing saved on our side" were absolute. The Tools source itself notes that
  its static host receives normal web request metadata and that Cloudflare
  security checks may process browser signals, so those phrasings could not be
  proven and were narrowed to what each source states.
- The ComplyEaze Bridge card does not say it "connects only to Tally on the same
  computer" without saying, in the same field, that the assistant's reads reach
  its AI provider. "Local connection only" is the README's own heading for the
  Tally connection, and the AI-provider sentence follows it.
- On 2026-10-07 the ComplyEaze Bridge card dropped "preview" (twice), the bare
  product short name, and "prepare vouchers that you approve before anything
  posts". The released README no longer calls the package a preview, and a
  prepared voucher file posts nothing by itself; the card now uses the README's
  own sentences.
- On 2026-10-14 the ComplyEaze Bridge card dropped "Posting has three known
  limits" and "You can mask party names or drop narration; amounts are always
  sent". The README at `mcp-v0.5.1` lists four posting limits, so the card no
  longer gives a count. It now says the setting shortens names, that neither
  choice hides amounts, GSTIN or PAN, and that a shortened name can still be
  identified. The README at that tag still names `mcp-v0.5.0` as the current
  release (line 30); GitHub lists `mcp-v0.5.1` as the latest release.

## Other notes

- security@complyeaze.com is the private security channel, named by the owner on 2026-09-30 (SECURITY.md and the /contact/ "Private security report" section).
- The word "free" was removed from the site on 2026-09-30 at the owner's direction, because none of the Pack, Tools or ComplyEaze Bridge READMEs state a price.
- /contact/ and /privacy/ name contact@complyeaze.com, the address the owner gave on 2026-09-30. The contact page asks readers to leave client names, tax IDs, passwords and files out of product questions.
- "Install Pack" links to the Chrome Web Store listing, which loads and is titled
  "ComplyEaze Pack: GST Return Downloader" (checked 2026-09-30).
- The hosted Tools site (tools.complyeaze.com) returned HTTP 525 on 2026-09-30; this historical result does not establish current availability. The pages now link to the source.


## Source links checked on 31 December 2026

GitHub returned public repositories for [Pack](https://github.com/ComplyEaze/pack) and [Tools](https://github.com/lamemustafa/complyeaze-tools). Both report master as their default branch. The Tools contents API returned [privacy](https://github.com/lamemustafa/complyeaze-tools/blob/726ec6e7ddf9fda1c38f221be6c950fafc330876/docs/privacy-local-first.md), [release gates](https://github.com/lamemustafa/complyeaze-tools/blob/726ec6e7ddf9fda1c38f221be6c950fafc330876/docs/release-gates.md) and [security](https://github.com/lamemustafa/complyeaze-tools/blob/726ec6e7ddf9fda1c38f221be6c950fafc330876/SECURITY.md). This checks the source links only. The sample receipts use fixed illustrative values.

All four Pack links returned HTTP 200 on 31 December 2026. They cover [privacy checks](https://github.com/ComplyEaze/pack/blob/master/docs/PRIVACY_QA.md), [security](https://github.com/ComplyEaze/pack/blob/master/SECURITY.md), [releases](https://github.com/ComplyEaze/pack/releases) and [issue reporting](https://github.com/ComplyEaze/pack/issues). This does not check the extension against a live account.

The home rent comparison illustrates the [ledger movement read](https://github.com/ComplyEaze/bridge/blob/78ee901db438dc1590a28d002793d309dae547d7/README.md) in Bridge. Both months and amounts are invented. The sample links to the same README so readers can check setup and limitations.
