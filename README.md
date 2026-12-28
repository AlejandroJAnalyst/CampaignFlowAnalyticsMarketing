# Marketing Campaign Analytics

> **In short:** I unified prospect and campaign data from four industries into one model and a Power BI dashboard that shows who to contact next and which campaigns engage best.

**Skills shown:** Python, pandas, ETL, data modeling, Power BI, marketing analytics.

> **Note:** This project is organized in branches: [Data](https://github.com/AlejandroJAnalyst/CampaignFlowAnalyticsMarketing/tree/Data) for the datasets, [ETL](https://github.com/AlejandroJAnalyst/CampaignFlowAnalyticsMarketing/tree/ETL) for the Python notebook and [Dashboard](https://github.com/AlejandroJAnalyst/CampaignFlowAnalyticsMarketing/tree/Dashboard) for the Power BI file.

## Key Insights

![Marketing campaign dashboard in Power BI](https://github.com/AlejandroJAnalyst/CampaignFlowAnalyticsMarketing/blob/Dashboard/screendashboardrhh.jpg?raw=true)

| Total Prospects | Open Rate | Click Rate | Reply Rate |
|:---:|:---:|:---:|:---:|
| 163 | 68% | 40% | 4% |

1. **The pipeline is full of opportunity:** 36% of prospects are being approached and 27% are already clients.
2. **Beauty and Fashion lead the database** with 49 and 47 prospects, followed by MLM (36) and Wellness (35).
3. **IP Beauty June 2025 is the most engaging campaign**, with 59 combined opens, clicks and replies.
4. **New Clients Beauty ranks second** with 44 interactions.
5. **Interest is high but replies are low:** a 68% open rate against a 4% reply rate.
6. **Data validation adds value:** 13% of prospects are flagged as Bad Data.

## Recommendations
1. Follow up with the prospects in the Approaching stage.
2. Reuse the IP Beauty approach in other industries.
3. Add a clear call to action to turn opens into replies.
4. Validate contact data before each send.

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
