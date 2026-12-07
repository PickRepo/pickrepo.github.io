# PickRepo UI review — Unslop-informed

**Review date:** 2026-10-19  
**Scope:** Static PickRepo interface, generated from `scripts/build-site.py` and `scripts/discovery.js`.

## Source and attribution

The audit-and-iteration approach was informed by [Unslop](https://github.com/heydamir/unslop), by Damir Sokolovsky (`@heydamir`), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This repository does not install or vendor the skill files; the review applies its general process to PickRepo’s own design and content. Attribution is recorded here; the review is adapted for PickRepo.

## Audit

- PickRepo already has a distinctive signal-atlas identity: ink-and-paper surfaces, an inline route map, a real repository specimen, and local, source-linked project imagery. These are product-specific and were retained rather than replaced with a generic template.
- The hero copy could be shorter and more direct in both languages; the list context and catalogue counts should remain explicit and data-derived.
- The old fallback art resembled a generic product-window mockup. A restrained typographic illustration is clearer as a stand-in and is explicitly captioned as neither a screenshot nor a sourced project image.
- Several successive CSS patches had accumulated in the generator. The visual rules are now consolidated into one focused source block so the generated stylesheet has a clear source of truth.
- Existing search, filters, list modes, score caveats, bilingual content, sponsor safeguards, and repository data are outside the visual change and remain intact.

## Direction and passes

1. **Keep the signature:** retain the atlas grid, route map, paper specimen, warm ink/paper palette, and real source-backed hero record.
2. **Clarify hierarchy:** use a concise bilingual hero headline, make the current-list label easier to scan, and keep the primary browse action and catalogue metadata legible.
3. **Improve trust cues:** simplify fallback illustration; retain explicit source links/captions and the distinction between sourced images and representative art.
4. **Polish the interface:** consolidate tokens and component styles, tune card spacing and link affordances, keep focus indicators visible, and honor reduced-motion preferences.
5. **Verify without changing product behavior:** rebuild the static site and check responsive layouts, locale switching, discovery interactions, routes, assets, ranking data, and sponsor state.

## Verification

- `python3 -m py_compile scripts/build-site.py` and `node --check scripts/discovery.js` passed; `python3 scripts/build-site.py` regenerated `site/` successfully.
- Generated catalogue: 153 repositories across five lists, including a 153-item all-time list sorted by current total stars; 50 default trending cards; 3 source-based guides; 106 sourced media records and 47 clearly labeled illustration fallbacks.
- Sponsor checks: `payment_verified: false`, `sponsorActive: false`, and the hero remains labeled **Example project**. `QuixiAI/nvdriver` remains an ordinary catalogue entry; it is not a sponsor placement.
- Browser QA (Playwright / Chromium 141): 1440px desktop, 390px and 320px phone widths had no horizontal overflow. Turkish/English switching, all-time, search, language filter, sorting, score weights/reset, repository details, reduced motion, and all local routes passed.
- A no-source repository rendered the explicit “Illustrative artwork · not a screenshot” fallback. The static asset/link scan passed; no console errors, failed requests, or external runtime requests were observed.
