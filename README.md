# ai4icer.github.io — portal

Bilingual (zh/en) portal homepage for ai4ic's open IC-design work: PLL Atlas,
ADPLL Lab, CPPLL Lab, IC Skill Shelf, all open projects, writing, and principles.
No build step, no external CDN/fonts/analytics. Three entries:
`index.html` (language router: IP region via ipapi.co country lookup,
fallback `navigator.language`, manual choice in localStorage),
`zh/index.html` (static Chinese, SEO-indexable), `en/index.html`
(static English); hreflang zh-CN/en/x-default + canonical on all three,
plus `sitemap.xml` and `robots.txt`.

Live: https://ai4icer.github.io/

## Maintenance

Numbers on the page and their sources:

- **PLL/VCO counts (1,205 + 90 = 1,295)** — from
  `ai4icer/phase-locked-loop-survey` dataset; they change with the weekly
  enrichment. When the survey counts change, update every occurrence in
  `index.html`, `zh/index.html`, and `en/index.html` (meta description, KPI strip, PLL Atlas card, project list,
  Writing card) in the same commit series, and keep them identical to the
  survey repo README, PLL Atlas, and the GitHub repo description.
- **208 fs** — ADPLL Lab default operating point, always labelled
  "model, not silicon".
- **241.9 fs integer-N / 330.6 fs fractional-N** — CPPLL Lab optimal-
  bandwidth model results (100 Hz–20 MHz integration, 3.6 GHz output,
  40 MHz good-tier reference, 66/66 tests), always labelled
  "model, not silicon".
- **11 skills / 22 offline tests** — recount in `ic-agent-skills`
  and `analog-checker-mcp` before changing.

Before pushing: privacy grep for server domains, ports, and personal
identifiers must be 0, all external links must return 200, and the page
must render without horizontal scroll at 390px width.

Data CC-BY 4.0 (ETH-EECIS subset MIT, Davami & Jang) · Code MIT.
- **Pinned project order** — stars descending, ties by `pushed_at`
  descending; each row shows ★ count and update date. Re-check with
  `gh api 'users/ai4icer/repos?per_page=30&type=public'` (fields
  `stargazers_count`, `pushed_at`) and re-sort `zh/index.html` +
  `en/index.html` together whenever stars or push dates change the order.
  Flagship cards keep their narrative order (PLL Atlas first).
