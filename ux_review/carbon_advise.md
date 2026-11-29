Senior Power BI UX/UI Review — ORYZA HUB (DIT PRICE)

1. Executive Summary & Overall Analysis

Your data model, time-intelligence measures (Spot, DoD %, MoM %, YoY %), and category structure provide strong analytical value. However, the current interface suffers from high visual density, competing filter zones, and preventable readability/accessibility defects—most notably a 10+ series "spaghetti" line chart, horizontally scrolling KPI cards and matrix columns, nested button frames, and an illegible white-on-light text collision. Shifting to a structured Filter → Executive Summary → Focused Trend/Ranking → Transposed Detail hierarchy will significantly increase executive comprehension and user adoption.

2. Key Weaknesses, Usability Issues & Adoption Risks

1. Critical Text Contrast Collision (Accessibility Defect): Beneath the chart title (DIT Price (THB/kg) : ปลายข้าว > Multiple Products), a white dynamic text string (Market Sentiment: Mild Bearish...) overlaps the light #F4F8F8 chart header and the top-left sub-product pills, making it nearly invisible.
1. Duplicate & Ambiguous Reset Controls: There is a Reset Filter button at the bottom of the left navigation rail and a second undo icon (↺) next to the date range picker on the right. Users cannot tell whether each resets the entire page, the date slicer, or only the category tabs.
1. Scrolling KPI Strip & Low-Signal 0.00% DoD: Using a horizontally scrolling card visual for 10+ sub-products forces executives to scroll just to see prices, while displaying • 0.00% DoD on every card hides the dramatic monthly and annual movements (+8.41% MoM, +41.78% YoY) shown at the bottom.
1. Crop Vintage Duplication (Regular vs. ใหม่): Regular and New Crop (ใหม่) grades have nearly identical figures (11.35 / 11.47 THB/kg) yet occupy separate KPI cards, chart lines, and matrix column groups—doubling visual clutter.
1. Clipped 36-Column Matrix: Pivoting 12 products across columns (THB/kg, MoM %, YoY % per product) creates horizontal scroll fatigue and visibly clips right-edge values (+39.38% cut off at the border).

1. Detailed 11-Point UX/UI Evaluation & Recommendations

Layout & Visual Hierarchy
Issue: KPIs sit above the category tabs and date slicers that filter them, violating top-to-bottom filtering logic. The thick teal outer border frame wastes ~5–8% of the 16:9 canvas.
Recommendation & Reasoning: Remove the outer teal picture frame and organize the page into four clear horizontal tiers: (1) Report Header & Sentiment Badge → (2) Unified Filter Bar → (3) 4 Fixed Executive KPIs → (4) 2:1 Chart Grid + Full-Width Table. Users naturally expect controls above the visuals they affect.
Color Palette & Accessibility
Issue: Heavy saturated teal dominates structural borders, while positive/negative percentages (+41.78%, -9.44%) in the matrix are plain black text with no visual encoding.
Recommendation & Reasoning: Reserve deep slate-teal (#0B4F59, WCAG AAA contrast) for navigation and active states on a neutral light-gray canvas (#F4F6F9) with white cards. Pair semantic emerald/crimson variance badges with directional triangles (▲ / ▼) so colorblind users never rely on hue alone.
Alignment, Spacing & Consistency
Issue: Uneven gaps between the KPI scrollbar, tab bar, and chart container; right-edge matrix numbers touch the frame border.
Recommendation & Reasoning: Enforce a strict 8px/16px spacing grid in Power BI (X, Y, Width, Height multiples of 8) with consistent 16px internal card padding.
Typography & Readability
Issue: Thai diacritics (ปข.เจ้า A1 เลิศ (ใหม่)) look cramped inside small pill slicers and right-side line labels.
Recommendation & Reasoning: Use a clean bilingual stack (Segoe UI / Leelawadee UI / Sarabun in Power BI), establish a 3-tier type scale (20–22px page title, 14–15px visual titles, 12–13px body/tables), and enable tabular numerals so decimal points align vertically.
Filter & Slicer Placement
Issue: Filters are scattered across three zones: top-middle category tabs, top-right date pickers, inside-chart sub-product pills (2 rows of 6 with weak selected/unselected contrast), and a bottom-of-chart zoom slider.
Recommendation & Reasoning: Consolidate slicers into one Global Filter Panel. Add a dedicated Crop Vintage (Regular / New Crop ใหม่ / All) segmented slicer, use high-contrast filled chips for selected sub-products, and replace the redundant chart zoom slider with quick Horizon presets (6M, 1Y, 3Y, 5Y) via Power BI Calculation Groups or Relative Date slicers.
Navigation Flow & Button Design
Issue: Left sidebar buttons (ORYZA FOB, CPI PRICE, DIT PRICE) sit inside redundant white-bordered rectangular boxes around rounded pills ("double-container" anti-pattern). Reset Filter is mixed into the page navigation rail.
Recommendation & Reasoning: Use single-layer navigation buttons with a crisp 3px active accent bar, and move Reset Filters (configured via a Power BI Reset all slicers button action) directly into the Filter Bar.
KPI Presentation
Issue: Individual product cards act like a wide table rather than executive KPIs.
Recommendation & Reasoning: Limit the top row to 4 non-scrolling Executive KPI Cards (Power BI New Card visual): Selected Basket Avg Spot, Benchmark Grade, Premium Grade, and High–Low Spread, enriched with MoM %, YoY %, and 6-month sparklines.
Chart Selection & Effectiveness
Issue: Plotting 10–12 rice grades over 5 years on one line chart creates overlapping spaghetti between 10–15 THB/kg and colliding right-end labels.
Recommendation & Reasoning: Split the row into an asymmetric 2:1 grid: 1. Left (2/3 width): Focused Price Trajectory Line Chart defaulting to ≤ 4 focus grades with a dashed category mean reference line. 2. Right (1/3 width): Ranked Horizontal Bar Chart comparing MoM % / YoY % (switched via a Power BI Field Parameter) so executives spot top movers in under two seconds.
Detail Matrix Design
Recommendation & Reasoning: Transpose Products onto Rows and place metrics (Spot, Nov Avg, Oct Avg, MoM %, YoY %, and an inline Power BI Sparkline) on columns. This eliminates horizontal scrolling and prevents clipped percentages. Provide a Field Parameter or Bookmark toggle if analysts want to switch to the Jul–Nov 2026 monthly columns view.
Mobile & Responsive Considerations
Recommendation & Reasoning: In Power BI Desktop's Mobile Layout view, hide the wide left sidebar, stack the 4 KPI cards in a 2×2 grid, place the ranked bar chart above the table, and rely on Power BI Mobile's native filter sheet rather than two rows of 12 pill buttons.
User Interaction & Discoverability
Recommendation & Reasoning: Add subtle subtitles indicating interactive behavior (e.g., "Hover points to inspect · Comparing 3 of 5 grades"), and use Power BI Report Page Tooltips on the line chart instead of crowding all 12 series labels onto the plot margin.

4. Alternative Layout Options

1. Layout A — Slim Left Navigation Rail (Recommended Default): Best when ORYZA HUB expands beyond 3–4 report pages (ORYZA FOB, CPI PRICE, DIT PRICE, plus future Export Volume or Paddy Price pages).
1. Layout B — Compact Top Navigation Header: Moves page tabs into the top header bar, reclaiming ~220px of full horizontal width for wide multi-period tables and side-by-side price charts. (You can toggle live between Layout A and Layout B in the prototype.)

Interactive HTML Redesign Prototype (Opened in Canvas)

I have built a self-contained, zero-dependency HTML prototype (index.html) in the Canvas demonstrating these improvements using the Broken Rice (ปลายข้าว) figures from your screenshot alongside clearly labeled wireframe placeholders:

Prototype Controls Bar: Toggle UX Design Callouts (On/Off) to inspect numbered Power BI design rationales inline, or switch live between Left Rail and Top Nav layouts.
Unified Slicer Bar: Test cross-filtering across Rice Categories, the Crop Vintage (Regular / New / All) slicer, Time Horizon (6M / 1Y / 3Y / 5Y), multi-select grade chips, and the single Reset Filters control.
Redesigned Visuals & Code Comments: Includes the 4-card KPI strip with sparklines, a collision-free SVG trend chart + MoM%/YoY% momentum bar chart, a transposed Product-First matrix (with a toggle to view Jul–Nov 2026 monthly history), and detailed UX/UI DESIGN DECISION comments inside the HTML/CSS source code.

Optional next step: If you would like a companion Power BI JSON Theme file (oryza-theme.json) or DAX Field Parameter snippets to apply this exact palette and typography directly in Power BI Desktop, just let me know!

Width (1280px) fits cleanly, height (720px) is too tall as currently stacked (~920px)—so you will need one compact adjustment for a non-scrolling Power BI 16:9 canvas.

Here is the exact 1280 × 720 pixel breakdown and how to make it fit cleanly in Power BI Desktop:

1. Horizontal Fit (1280px Width) — Fits Well with Minor Tuning

Current prototype width math: A 224px left rail leaves 1056px for the workspace.
4 KPI Cards: ~246px wide each (12px gaps) — fits easily.
2:1 Chart Row: ~680px Line Chart + 340px Ranked Bar Chart — fits easily.
7-Column Transposed Table: Needs ~720–850px — fits with zero horizontal scrolling.
One tight spot at 1280px: Putting all 6 Thai category tabs + Crop toggle + Horizon buttons + Reset Filters on one single horizontal row inside 1056px will feel crowded.
Fix: Narrow the left navigation rail from 224px to 170–180px (reclaiming ~50px), or use Layout B (Top Navigation) so visuals get the full 1248px width.

2. Vertical Fit (720px Height) — Needs Compression or a Bookmark Toggle

Because the web prototype includes generous web padding, a 2-row filter panel, 270px-tall charts, and a full table, its total vertical height is ~920–950px. On a locked 1280 × 720 Power BI page, stacking all of those at web height will force you to shrink visuals too much or scroll inside the matrix.

You have two proven Power BI ways to fit 1280 × 720 cleanly:

Option A: Exact Single-Screen 720px Pixel Budget (Keep All Sections Visible)

Tighten spacing from 16–24px to a 10–12px Power BI grid and compact the card heights:

Zone Y Position Height Notes for Power BI (1280 × 720)

1. Header + Page Meta 12 px 36 px Title on left, Sentiment pill + Date freshness on right
2. Compact Filter Bar 56 px 68 px Row 1 (34px): Category tabs + Date/Horizon + Reset · Row 2 (30px): Grade chips + Crop dropdown
3. 4 Executive KPI Cards 134 px 82 px Place sparkline beside the number instead of above it
4. 2:1 Chart Row 226 px 248 px Left Line Chart (710 × 248) + Right Momentum Bar (358 × 248)
5. Product-Row Matrix 484 px 224 px Compact row padding (22–24px per row) fits Header + 6–7 rice grades cleanly
   Bottom Margin — 12 px Total = 720 px exact (zero page scroll, zero clipped columns)

(With a 180px Left Rail + 16px left/right padding, your main workspace width is 1068px.)

Option B: Bookmark View Switcher (Best Visual Breathing Room on 1280 × 720)

If stakeholders prefer larger charts (360–400px tall) and larger fonts:

Keep the Header (40px) + Filter Bar (72px) + 4 KPI Cards (96px) pinned at the top (~230px total).
Use the remaining 470px for a Power BI Bookmark Navigator toggling between:

1. Price Trends & Momentum (Full 460px-tall Line Chart + Ranked Bar Chart)
2. Detailed Price Matrix (Full 460px-tall Product & Monthly Breakdown Table showing 12–15 rows without scrolling)

Would you like me to update the HTML prototype in the Canvas to lock onto an exact 1280 × 720 (16:9) frame using Option A or Option B so you can inspect the real 1:1 proportions directly?
