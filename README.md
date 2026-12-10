# WOC Capital Investment Decision Support | IS 3060 Group 8

**Track:** E, Finance (Financial Analytics and Decision Support)
**Team:** Aarav Gore (Project Lead), Johnny Hollander (Data Analyst), Kenyon Mackintosh (Risk and Governance), Michael Lettig (Presentation Lead)

## Problem
Wasatch Outfitters Collective (WOC) makes big capital investment decisions mostly on managers' gut feel, and the numbers they need are spread across separate spreadsheets. Our analysis of WOC's investment data shows about $11.0M invested with a portfolio ROI of roughly -6.3%, and most individual investments losing money. With a fourth location coming, WOC needs a consistent, data-driven way to decide where capital goes.

## Recommendation
Build a centralized financial decision support system that pulls WOC's financial and operational data into one place so managers can compare investments across locations before committing money, backed by a standard approval process.

**Live prototype demo:** [WOC Capital Request Portal](https://aaravgore.github.io/IS3060-Group-Project/lab7-web-app/index_v4.html)

## Track E Milestones

| # | Milestone | Lab | Folder | Artifact |
|---|---|---|---|---|
| 1 | Financial Performance Analysis | Lab 2: Tableau | [`lab1-tableau/`](lab1-tableau/) | `Part2_WOC_Dashboard.twbx` and `WOC_Dashboard_Screenshot.png`. High-end skis are the only asset type with positive ROI; tour vans and store remodels lose money. |
| 2 | Decision Support & Business Analysis | Lab 6: Gemini | [`lab6-collaboration/`](lab6-collaboration/) | Team Google Doc (PDF copy plus link) with AI-assisted business analysis and a go/no-go recommendation |
| 3 | Executive Decision Dashboard Prototype | Lab 3: Thunkable | [`lab3-mobile-app/`](lab3-mobile-app/) | WOC ROI Calculator app: share link and `WOC_App_Screenshots.pdf` |
| 4 | Cloud Analytics Evaluation | Lab 5: Google Cloud | [`lab5-cloud/`](lab5-cloud/) | Google Cloud VM with NGINX, plus cost, performance, and scalability reflection |
| 5 | AI-Assisted Dashboard Prototype | Lab 7: ChatGPT web page | [`lab7-web-app/`](lab7-web-app/) | Vibe-coded request tracker (`index_v1` to `v3.html`), then the WOC Capital Request Portal (`index_v4.html`, [live demo](https://aaravgore.github.io/IS3060-Group-Project/lab7-web-app/index_v4.html)), plus `Lab7_Process_Improvement_Evidence.pdf` and `Prototype_v4_WOC_Prompt_Log.md` |
| 6 | Financial Governance & Implementation | (Lab 11 not assigned) | [`implementation-plan/`](implementation-plan/) | Phased rollout, governance rules, training, and success metrics |

## Supporting Artifacts

| Folder | Lab | What it is |
|---|---|---|
| [`data/`](data/) | | WOC Track E dataset (`woc_track_e_finance.csv`) used across the project |
| [`lab4-sql-database/`](lab4-sql-database/) | Lab 4: SQL | AI-assisted SQL database investigation, showing how relational data is queried |
| [`lab8-ai-social-media-assistant/`](lab8-ai-social-media-assistant/) | Lab 8: AI assistant | Custom AI assistant: instructions, knowledge base, testing, and evaluation |
| [`lab9-cybersecurity-risk/`](lab9-cybersecurity-risk/) | Lab 9: Cyber crisis | Risk and evidence workbook, incident timeline, and board decision memo. Informs the security controls in the implementation plan. |
| [`lab10-ai-outsourcing/`](lab10-ai-outsourcing/) | Lab 10: AI strategy | Teachable Machine prototype, test results, outsourcing search, and proposal |

## How It Connects
The Tableau dashboard (Milestone 1) shows where WOC's money is and isn't paying off. The Gemini analysis (Milestone 2) frames the decision process. The ROI calculator and web prototype (Milestones 3 and 5) turn that into tools a manager uses before approving a purchase. The cloud evaluation (Milestone 4) shows how the data can live in one scalable place, and the implementation plan (Milestone 6) covers governance, security, and rollout across all four locations.
