# PickRepo — design brief and system

## Brief

- **Product:** PickRepo is an independent, static guide to public GitHub repositories.
- **Audience:** curious, non-specialist visitors who want to search, compare and understand open-source projects.
- **Job:** help a visitor find a repo, understand why it appears in a list, then continue to the owner's official source.
- **Constraints:** GitHub Pages only; no account, server, AI, database, payment or visitor tracking. Keep Turkish and English, automatic browser-language selection plus manual switching, source-based guides, privacy/terms pages, local repo imagery, and the default Yükselenler list sorted by total stars.

## Concept selection

| Concept | Rule | Anchor | Originality / fit / feasibility / portability |
|---|---|---|---|
| **Signal atlas** | Treat the catalogue as an atlas of public-project signals: each repo is an indexed specimen, and visitors can tune which signals matter. | PickRepo groups repositories by topics, activity, community and context, with a browser-only score tuner. | 4 / 5 / 5 / 1 |
| Field notes | Present each project like a concise research note with source, limits and next steps. | The bilingual, source-linked guides. | 3 / 4 / 5 / 3 |
| Open-source shelf | Make the index feel like a shelf of useful tools. | Repositories are things visitors can install or inspect. | 2 / 3 / 4 / 4 |

**Selected:** Signal atlas. It is specific to how PickRepo works and shapes the hero, score tuner, repository records and guide content without pretending that a score means quality or safety.

## Concept card

- **Idea:** PickRepo maps public repositories by their observable signals and lets each visitor tune the index locally.
- **Metaphor:** a field atlas / signal map, not a leaderboard claiming to measure quality.
- **Signature:** a high-contrast ink-and-paper hero with an inline signal route and a real catalogue specimen; below it, an adjustable discovery instrument and a readable repository index.
- **Emotion:** clear, curious and trustworthy; the page explains its limits as readily as its findings.
- **Motion verb:** index, then settle. Cards lift slightly on hover or focus; controls respond immediately. No loader, WebGL, scroll-jacking or motion required to read the site.
- **Shareable frame:** square-edged ink hero, warm graph-paper grid, custom signal map, and a paper repository specimen with its source link.

## Art direction

- **Ground / paper:** `#F7F3EA` — warm index-card stock.
- **Ink / dark surfaces:** `#1A1517` — near-black canvas for the header and hero.
- **Paper text:** `#1A1517`; readable supporting text: `#4A3B25`.
- **Dark text:** `#F7F3EA`; secondary dark text: `#D3C3A8`.
- **Accent:** `#EECB96` — signal marker and primary action.
- **Secondary warm tones:** `#F7DEBB`, `#E4C9A5`, `#B39264`, `#594933`.
- **Typography:** local/system sans for UI, records and repo names; Georgia for the display headline; a restrained local monospaced face for the inline atlas label. No remote font request.
- **Grid:** a desktop two-column editorial hero, with a real repository sample overlapping the signal map; on phones the copy stacks above the map and specimen. Controls group as one instrument panel; repository records stay in a vertical index.
- **Shape:** square corners, thin warm borders, visible grid lines and a hard offset shadow for the paper specimen. Avoid generic rounded SaaS cards and decorative gradients that obscure content.

## Interaction and accessibility

- Default Yükselenler stays ordered by total stars. The all-time view ranks the entire current PickRepo catalogue by current total stars; it is not a global GitHub ranking. The discovery score is an optional, clearly qualified alternative.
- The hero shows an ordinary catalogue example by default. Only a repository configured after manual payment verification may be labeled as sponsored; that placement stays separate from organic discovery rankings and scores. Sponsored placement is not a quality or security claim.
- Search, topic/language filters, sorting, list switching and score weights remain client-side and temporary.
- Primary links get visible focus and hover states; tap targets stay comfortable; focus rings are high contrast.
- The page has a skip link, semantic landmarks, live result count, reduced-motion support and bilingual interface text.
- The signal map is inline SVG and decorative. Repo imagery is downloaded locally from the owner-set GitHub page preview first, then README or repository files; if no usable source image exists, the clearly captioned illustration remains. The illustration carries no information needed to use the site.

## QA target

Check desktop, tablet and 320px/390px phone layouts; English and Turkish; keyboard focus; reduced motion; search/filter/sort/weight interactions; all local routes and images; horizontal overflow; JavaScript errors; and WCAG AA accessibility. Keep the output static and avoid runtime requests to image or font CDNs.

## Design review provenance

The staged UI review was informed by [Unslop](https://github.com/heydamir/unslop), by Damir Sokolovsky (`@heydamir`), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The review applies its general audit-and-iteration approach to PickRepo; no skill files are installed or vendored. See [`UNSLOP-REVIEW.md`](UNSLOP-REVIEW.md) for the audit, design passes, and verification record.
