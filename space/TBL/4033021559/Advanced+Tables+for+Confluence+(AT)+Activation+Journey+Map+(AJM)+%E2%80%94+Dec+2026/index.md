# Advanced Tables for Confluence (AT) Activation Journey Map (AJM) — Dec 2026

*Aligned with Amplitude license-level custom events as of 18 Dec 2026. Supersedes Aug 2025 AJM text where noted. Core PM: Alex Dolara. Growth PM: Nikki Zavadska.*

**Event migration (legacy + modern)**  
Advanced Tables Cloud is migrating instrumentation from **MacroRendered** to **MacroViewed**. Newer builds also emit **MacroCreated** at macro insertion. Not all customers are on migrated versions — license-level custom events must include **both** legacy and modern source events with **the same property filters** where those properties are sent.

## Activation journey (license level)

| Moment | Sign up | Setup Moment | Aha Moment | Habit Moment |
| --- | --- | --- | --- | --- |
| User definition | First visit to any app page or first macro touch | First configured Advanced Tables macro inserted on a page | First successful render/view of configured macro(s) without errors | 5th successful render/view within 30 days from Sign up |

## Event triggers (Amplitude custom events)

### Sign up

Custom event **Sign up** — first time per user:

- `PageViewed` where `page_name` is `getting-started` and/or `global-configuration`
- OR `MacroRendered` (legacy clients)
- OR `MacroCreated` (modern clients — replaces `MacroSaved` in prior doc)

### Setup Moment

Custom event **Setup** — same filters on `MacroRendered`, `MacroViewed`, and `MacroCreated`:

| Macro | Configured criteria |
| --- | --- |
| Table Plus | `macro_type = table-plus` AND col\_types\_flag, column\_calculation\_flag, auto\_total\_row = true |
| JSON table | `macro_type = json-table` AND (insert\_text\_flag OR source\_location\_flag OR profile\_flag) |
| CSV table | `macro_type = csv-table` AND (insert\_text\_flag OR source\_location\_flag OR profile\_flag) |
| Attachment table | `macro_type = attachments-table` |
| Native Table Enhancer | `macro_type = native-table-enhancer` on MacroViewed / MacroCreated |

### Aha Moment

- `MacroRendered` OR `MacroViewed` where `load_successful = true`

### Habit Moment

- `MacroRendered` OR `MacroViewed` where `load_successful = true`; habit moment = 5× within 30 days from Sign up in Accelerate/chart definition

## Notes

1. Each milestone follows the previous (Setup after Sign up).
2. Each milestone fires once per user in AJM reporting.

## Growth review resolution (Dec 2026)

Amplitude branch `ajm-at-alignment-dec-2026` mirrors property filters on MacroViewed and adds configured MacroCreated for Setup. Copy this content into the PM-space AJM page Claudia commented on; close threads referencing this revision.