# Prototype v4: WOC Capital Request Portal (prompt log)

`index_v4.html` adapts the Lab 7 request intake and tracking pattern (v1 to v3) to the Wasatch Outfitters Collective capital investment problem. It was built with AI-assisted coding (Claude), using the team's WOC dataset (`data/woc_track_e_finance.csv`).

## Prompts and iterations

1. **Adapt the prototype to WOC.** "Our Lab 7 prototype is for a fictional investment club, not WOC. Rebuild it as a WOC capital request portal that matches our future-state process on slide 6."
2. **Use our real data.** Past ROI by store and asset was calculated from the 400 investments in our dataset (net profit / initial cost) and built into the page, so a request shows how that asset did at that store in 2025.
3. **Add the ROI check.** The form calculates projected year-1 ROI from cost, expected revenue, and maintenance. If past ROI or projected ROI is negative, the request is flagged, needs at least 50 characters of justification, and goes to "Finance review."
4. **Add the shared tracker.** One table of requests with status, projected ROI, and past ROI, filterable by store and status, plus summary cards and a store-by-asset ROI table.
5. **Test.** Submitted a flagged request (High-End Skis, Downtown SLC, past ROI -34.1%) to confirm the warning, the justification rule, and that it lands in the tracker as "Finance review."

## How it supports the WOC solution

- Step 1 of the future state: one standard request form replaces informal requests.
- Step 2: shows that asset's past ROI at that store before approval.
- Step 3: low projected ROI requires extra justification.
- Step 4: the Finance Director works from one shared tracker.

Sample requests in the tracker are illustrative.
