# PickRepo — design brief and system

## Brief

- **Product:** PickRepo is an independent, static guide to public GitHub repositories.
- **Audience:** curious, non-specialist visitors who want to search, compare and understand open-source projects.
- **Job:** help a visitor find a repo, understand why it appears in a list, then continue to the owner's official source.
- **Constraints:** GitHub Pages only; no account, server, AI, database, payment or visitor tracking. Keep Turkish and English, automatic browser-language selection plus manual switching, source-based guides, privacy/terms pages, local repo imagery, and the default Yükselenler list sorted by total stars.

## Concept selection

| Concept | Rule | Anchor | Originality / fit / feasibility / portability |
|---|---|---|---|
| **Signal atlas** | Treat the catalogue as an atlas of public-project signals: each repo is an indexed specimen, and visitors can tune which signals matter. | PickRepo already groups repositories by topics, activity, community and context, with a browser-only score tuner. | 4 / 5 / 5 / 1 |
| Field notes | Present each project like a concise research note with source, limits and next steps. | The bilingual, source-linked guides. | 3 / 4 / 5 / 3 |
| Open-source shelf | Make the index feel like a shelf of useful tools. | Repositories are things visitors can install or inspect. | 2 / 3 / 4 / 4 |

**Selected:** Signal atlas. It is specific to how PickRepo works and can shape the hero, score tuner, repo list, metadata and motion without pretending that a score means quality or safety.

## Concept card

- **Idea:** PickRepo maps public repositories by their observable signals and lets each visitor tune the index locally.
- **Metaphor:** a field atlas / signal map, not a leaderboard claiming to measure quality.
- **Signature:** adjust the discovery weights and see the repository order and scores update in the current browser tab.
- **Emotion:** clear, curious and trustworthy; the page should explain its limits as readily as its findings.
- **Motion verb:** index, then settle. Cards lift slightly on hover or focus; controls respond immediately. No loader, WebGL, scroll-jacking or motion required to read the site.
- **Shareable frame:** the dark atlas header with a precise signal-map graphic above a ranked, image-led repository index.

## Art direction

- **Ground:** `#1A1517` — ink-dark canvas.
- **Surface / card:** `#F7F3EA` — warm paper for repository records.
- **Primary text on dark:** `#F7F3EA`.
- **Muted text:** `#AE9877` (dark surfaces) and a darker brown on paper surfaces for AA contrast.
- **Accent:** `#EECB96` — signal marker and primary action.
- **Secondary warm tones:** `#F7DEBB`, `#F6D6A5`, `#E4C9A5`, `#B39264`, `#594933`, `#4A3B25`.
- **Typography:** one local/system sans stack for Turkish, English and repo names; a restrained monospaced face only for compact index/metadata labels. No remote font request.
- **Grid:** wide editorial frame for the hero; controls grouped as one instrument panel; repository records remain a readable vertical index. On phones the hero, controls and cards are recomposed into one column.
- **Shape:** mostly square corners with small, consistent radii; thin warm borders instead of generic rounded SaaS cards.

## Interaction and accessibility

- Default Yükselenler stays ordered by total stars. The discovery score is an optional, clearly qualified alternative.
- Search, topic/language filters, sorting, list switching and score weights remain client-side and temporary.
- Primary links get a visible underline/arrow movement; cards respond to hover and keyboard focus. Focus rings are high-contrast.
- The page has a skip link, semantic landmarks, live result count, working reduced-motion mode and mobile tap targets.
- The radar illustration is inline SVG; repo images stay local. The illustration is decorative and never carries information needed to use the site.

## QA target

Check desktop and 390px mobile, the English and Turkish locales, keyboard focus, reduced motion, search/filter/sort/weight interactions, all local routes and images, horizontal overflow, JavaScript errors and WCAG AA color contrast. Keep the output static and avoid runtime requests to image or font CDNs.
