# U.S. Cities Population Shifts (1920–2024)

An interactive, animated HTML visualization of 100+ years of American urbanization across **116 major U.S. cities in all 50 states + Washington, D.C.** (1920–2024 U.S. Census Bureau data).

## Features
- **Albers USA Interactive Map**: All 50 states (with Alaska & Hawaii insets) rendered via D3 + `us-atlas` TopoJSON, with an automatic offline fallback projection.
- **60fps Animated Proportional Bubbles**: Bubble area scales with city population; toggle color encoding between **10-Year Population Shift** (booming vs. shrinking cities) and **U.S. Census Region**.
- **Weighted Center of Urban Population Trail**: Tracks the century-long southwest drift of America's urban population center.
- **Synchronized Analytics Sidebar**:
  - **Top 15 Cities** live bar-chart race
  - **Boom & Bust** fastest-growing and steepest-declining cities per decade
  - **Regional Shift** stacked-area chart (Northeast, Midwest, South, West)
- **City Detail Inspector**: Click any city to view its 1920–2024 sparkline, peak year, 100-year multiplier, and historical context.

## Local Preview
Open `index.html` directly in any browser, or run a local server:
```bash
python3 -m http.server 8765
```

## Deploy to Cloudflare Pages
1. Connect this GitHub repository in the **Cloudflare Dashboard → Workers & Pages → Create → Pages**.
2. **Framework preset**: `None`
3. **Build command**: *(leave blank)*
4. **Build output directory**: `/`
5. Click **Save and Deploy**.
