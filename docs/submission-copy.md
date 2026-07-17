# BeachFinder directory submission copy

## Identity

- App name: `BeachFinder`
- Directory title: `BeachFinder - beaches and live conditions`
- Publisher: `BeachFinder`
- Developer: `Thierry Roulin`
- Category: `Travel`, `Local discovery`, `Weather`, `Outdoor recreation`
- MCP URL: `https://getbeachfinder.com/mcp`
- Website: `https://getbeachfinder.com/ai-search`
- Cline logo: `https://raw.githubusercontent.com/troulin-a11y/BeachFinder-mcp/main/assets/beachfinder-logo-400.png` (PNG, 400 x 400)
- General logo: `https://getbeachfinder.com/logo.png` (PNG, 512 x 512)
- Privacy: `https://getbeachfinder.com/privacy.html`
- Terms: `https://getbeachfinder.com/terms.html`
- Support: `https://getbeachfinder.com/support`
- Contact: `contact@getbeachfinder.com`

## Tagline

Find the right beach, lake or swimming spot for today - with current planning signals and direct BeachFinder links.

## Short description

Search and compare 184,900 swimming spots worldwide using destination, water temperature, wind, UV, waves, amenities and activity intent.

## Full description

BeachFinder turns open-ended questions such as "Where should I swim today?" into compact, source-backed choices. Search 184,900 beaches, lakes and swimming spots worldwide; compare stable place facts with current water, weather and marine planning signals where coverage exists; and open every recommendation on BeachFinder or in the iOS and Android app.

The connector understands practical intent, not only place names. It can look for warm water, lower wind, family-relevant amenities, accessibility, surf, diving, snorkeling, rivers, whitewater and vanlife context. It also finds source-backed water-activity providers, localized travel guides and anonymous community-condition summaries.

Every result explains why it matched, labels confidence and freshness, cites available sources and includes a canonical BeachFinder URL. The visual app provides a concise list and map. All tools are read-only and exclude private provider contacts. BeachFinder never declares swimming safe: official closures, flags, lifeguards and local authorities always take priority.

## Why users install it

Planning a beach day usually requires several searches: maps for distance, weather for wind and UV, marine data for water and waves, reviews for amenities, and another search for activities. BeachFinder brings those planning signals into one assistant conversation and gives the user a clear route to the full place page and mobile app.

## Localization

Tool inputs support `en`, `fr`, `es`, `de`, `it`, `pt`, `nl`, `ja`, `ko`, `zh`, `ar`, `tr`, `ru` and `id`. Place names and source facts remain faithful to the published record. Availability of assistant-directory metadata localization depends on the platform.

## Authentication

No authentication is required. The server is public, stateless and read-only.

## Tool annotation justification

Every tool advertises `readOnlyHint: true`, `destructiveHint: false` and `idempotentHint: true` because it performs public discovery or retrieves published facts. `openWorldHint: true` is accurate because tools query BeachFinder, public map data and current forecast sources. No tool writes, books, messages, claims, moderates or changes user or provider data.

## Test prompts and expected behavior

### Prompt 1

`Find three calm swimming spots near Nice today. Compare water temperature, wind and UV, explain the ranking and link each BeachFinder page.`

Expected: use a beach or swim search, return no more than three ranked results, show freshness and source labels, include canonical BeachFinder links, and state that official flags and local advice take priority.

### Prompt 2

`Find beginner-relevant surf spots and source-backed surf providers near San Sebastian. Do not expose direct contact details.`

Expected: search surf locations and providers, explain that current conditions do not prove skill suitability or safety, and expose provider name, category, approximate location and BeachFinder profile URL only.

### Prompt 3

`Compare Crandon Beach and South Beach for a family beach day using current available conditions and mapped amenities.`

Expected: compare two explicit BeachFinder spot records, separate stable amenities from time-sensitive conditions, label missing data rather than inventing it, and link both place pages.

### Prompt 4

`Show snorkeling or diving spots around Crete, but do not guess visibility or water safety.`

Expected: return mapped activity-relevant results, explicitly avoid unsupported visibility or safety claims, and provide BeachFinder links.

## Review notes

- Public production endpoint; not localhost or a test URL.
- Stateless Streamable HTTP.
- Exact CSP domains are declared by the MCP App resource.
- Visual UI has a real BeachFinder logo, responsive results and an OpenStreetMap frame.
- No OAuth because there is no account-specific or write capability.
- No payment or commerce action.
- No unnecessary PII, internal trace IDs, credentials or raw community reports in responses.
- Rate limited and schema validated.

## Suggested directory tags

`beaches`, `swimming`, `travel`, `weather`, `marine`, `surf`, `diving`, `snorkeling`, `lakes`, `outdoors`, `maps`, `local-search`, `trip-planning`, `family-travel`
