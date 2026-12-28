# Marketing Campaign Analytics

> **In short:** I unified prospect and campaign data from four industries into one model and a Power BI dashboard that shows who to contact next and which campaigns engage best.

**Skills shown:** Python, pandas, ETL, data modeling, Power BI, marketing analytics.

## Project Context
A marketing and recruiting team works with prospects from four industries: Beauty, Fashion, Wellness and MLM. Their information was spread across separate lists and campaign exports, so it was hard to know who had been contacted, how they responded and what to do next.

**The challenge:** bring everything into one view to follow each prospect and measure every campaign.

**The solution:** a Python pipeline that cleans and unifies the data, and a Power BI dashboard that shows each prospect with their stage, campaign and engagement.

**Business questions:**
1. Which campaigns get the best response?
2. Where is each prospect in the pipeline?
3. Who should the team contact next?

*This is a portfolio project built with fictional data.*

> **Note:** This project is organized in branches: [Data](https://github.com/AlejandroJAnalyst/CampaignFlowAnalyticsMarketing/tree/Data) for the datasets, [ETL](https://github.com/AlejandroJAnalyst/CampaignFlowAnalyticsMarketing/tree/ETL) for the Python notebook and [Dashboard](https://github.com/AlejandroJAnalyst/CampaignFlowAnalyticsMarketing/tree/Dashboard) for the Power BI file.

## Key Insights

![Marketing campaign dashboard in Power BI](https://github.com/AlejandroJAnalyst/CampaignFlowAnalyticsMarketing/blob/Dashboard/screendashboardrhh.jpg?raw=true)

| Total Prospects | Open Rate | Click Rate | Reply Rate |
|:---:|:---:|:---:|:---:|
| 163 | 68% | 40% | 4% |

### Findings and Actions

| What we found | What to do |
|:---|:---|
| **Beauty is the engagement engine.** IP Beauty (59) and New Clients Beauty (44) generate 103 of 183 campaign interactions, about 56%. | Use the Beauty messaging as the template and test it in Wellness and Fashion. |
| **People are curious but do not answer.** 68% open and 40% click, yet only 4% reply. About 1 reply for every 10 clicks. | End each email with one simple question or a meeting link, and follow up with everyone who clicked. |
| **The fastest revenue is already in the funnel.** 36% of prospects are in Approaching, the largest stage. | Give this group a follow up sequence with a named owner before adding new contacts. |
| **Existing clients are a strong base.** 27% of prospects are already clients. | Offer them a referral or upsell campaign. |
| **About 1 in 5 contacts cannot be worked.** 13% are Bad Data and 8% are Do Not Contact. | Validate emails and exclude these groups before every send. |
| **Fashion is large but quiet.** It is the second industry (47 prospects), while its New Clients campaign has the fewest interactions (13). | Test new subject lines and content with a small Fashion group. |
| **Cold contacts need a different approach.** 14% of prospects are Cold. | Move them to the newsletter and bring them back when they click. |

## Campaign Types
| Type | Objective |
|:---|:---|
| New Clients | Generate new opportunities |
| Impact Player | Deepen engagement with high potential prospects |
| Newsletter | Keep prospects and candidates informed |

## Process
1. **Ingest** prospect lists and campaign exports from Excel.
2. **Clean** by standardizing names and fields and removing duplicate emails.
3. **Unify** all prospects into a master table with industry and Global Stage.
4. **Visualize** the results in Power BI.

## Dashboard
The Power BI report includes total prospects, distribution by industry and stage, open, click and reply rates, results by campaign, a prospect table and filters by name, company, email, industry and campaign.

## Repository
| Branch | Content |
|:---|:---|
| [main](https://github.com/AlejandroJAnalyst/CampaignFlowAnalyticsMarketing/tree/main) | ETL notebook and this README |
| [Data](https://github.com/AlejandroJAnalyst/CampaignFlowAnalyticsMarketing/tree/Data) | Source and final datasets |
| [ETL](https://github.com/AlejandroJAnalyst/CampaignFlowAnalyticsMarketing/tree/ETL) | Python ETL notebook |
| [Dashboard](https://github.com/AlejandroJAnalyst/CampaignFlowAnalyticsMarketing/tree/Dashboard) | Power BI file |

## Tools
Python, pandas, NumPy, thefuzz, Power BI, GitHub.

## Disclaimer
All data in this repository is fictional and intended for demonstration purposes only.
