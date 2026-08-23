# VAST 4.3 Samples

VAST 4.3 (December 2022) is the current released version. It did not publish a new XSD. These documents declare `version="4.3"` and validate against the VAST 4.2 schema, which IAB Tech Lab still treats as authoritative for 4.3.

4.3 deltas vs 4.2:

- `<InteractiveCreativeFile>` may contain an inline `data:` URI (small SIMID payloads)
- `[PLAYBACKMETHODS]` macro value `7` (continuous play). Literal `[MACRO]` tokens are not `xs:anyURI`, so tracking URLs in these files are plain HTTPS; substitute macros at request time.
- macros list moved to https://interactiveadvertisingbureau.github.io/vast/vast4macros/vast4-macros-latest.html

There is no VAST 4.4 folder here. `vast_4.4.xsd` on InteractiveAdvertisingBureau/vast is still marked draft. CTV Ad Portfolio signaling is final, but IAB's own examples keep `version="4.2"`. Pause and Screensaver static samples below are 4.2-schema-valid NonLinear tags plus AdCOM extensions. Video NonLinear (`<MediaFiles>` under `<NonLinear>`) waits on the 4.4 schema.

| File | What it shows |
| --- | --- |
| `Inline_Simple.xml` | Minimal 4.3 InLine linear |
| `Inline_Linear_Tag-test.xml` | Full linear: quartiles, mezzanine, two UniversalAdId registries |
| `Inline_SIMID_URL-test.xml` | SIMID via HTTPS URL plus `interactiveStart` (not in 4.0–4.2 folders) |
| `Inline_SIMID_Data_URI-test.xml` | 4.3 `data:text/html` InteractiveCreativeFile |
| `Ad_Verification-test.xml` | OMID `Verification/@vendor` and `browserOptional` |
| `Wrapper_Tag-test.xml` | Wrapper `ClickThrough` pointing at `Inline_Simple.xml` |
| `Inline_Skippable_Tag-test.xml` | `skipoffset` plus `skip` tracking |
| `Closed_Caption_Test.xml` | `ClosedCaptionFiles` before `MediaFile` |
| `Inline_Companion_Tag-test.xml` | Companion + linear with distinct creative ids |
| `CTV_Pause_Static-test.xml` | CTV Ad Portfolio Pause, static, AdCOM `plcmt` 5 |
| `CTV_Screensaver_Static-test.xml` | CTV Ad Portfolio Screensaver, static, AdCOM `plcmt` 6 |

Standalone ads omit `Ad/@sequence` so a wrapper with `allowMultipleAds="false"` can still play them.

URLs are HTTPS. Media files reuse the same IAB public MP4s as the 4.2 samples.
