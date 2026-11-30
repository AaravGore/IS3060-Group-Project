# WOC Financial Decision Support System: Implementation and Governance Plan

**Track E, Milestone 6** | IS 3060 Group 8

## Goal
Replace gut-feel capital decisions with one standard, data-driven process across Downtown SLC, Park City, Sandy, and the planned fourth location. Our Lab 2 analysis found about $11.0M invested at a portfolio ROI of roughly -6.3%, so the first priority is visibility before the next big purchase.

## Roadmap

| Phase | Timing | What happens | Owner |
|---|---|---|---|
| 1. Data foundation | Month 1-2 | Combine the separate spreadsheets into one cloud data source (Lab 5). Set standard fields: initial cost, revenue, maintenance cost, net profit, ROI, location, asset type. | Finance Director + IT |
| 2. Dashboard rollout | Month 2-3 | Publish the Tableau dashboard (Lab 2) to executives and the Finance Director. Pilot at one location first. | Finance Director |
| 3. Manager tools | Month 3-4 | Roll out the ROI calculator (Lab 3) and request tracker (Lab 7) so store managers submit every capital request with numbers. | Store Managers |
| 4. Standard approval | Month 4-6 | All requests over a set dollar threshold need a projected ROI and dashboard review before approval. Apply to the fourth location from day one. | Executive Leadership |
| 5. Review and improve | Quarterly | Compare projected vs. actual ROI for approved assets and adjust thresholds and forecasts. | Finance Director |

## Governance
- **Data owner:** Finance Director owns the data and the reporting standards. One source of truth, no side spreadsheets.
- **Approval rules:** written thresholds for who can approve what amount, applied the same way at every location.
- **Access and security:** role-based access, MFA on all accounts, and regular backups (lessons from Lab 9).
- **AI use:** AI can draft summaries and analysis (Labs 8 and 10), but a person checks every number before it reaches a decision.

## Stakeholder Adoption and Training
- **Executives:** short dashboard walkthrough focused on the three numbers that matter (ROI, maintenance cost, net profit by location).
- **Store managers:** a 1-hour hands-on session on the ROI calculator and request process, plus a one-page guide.
- **Change management:** start with the pilot location, share early wins (for example, catching a low-ROI request before it was approved), then expand.

## Success Metrics
- 100% of capital requests above the threshold include a projected ROI.
- Portfolio ROI trends from negative toward positive within 12 months.
- Fewer approved assets with maintenance costs higher than revenue.
- Managers and executives use the dashboard monthly.
