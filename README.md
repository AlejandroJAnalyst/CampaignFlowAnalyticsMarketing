# Marketing Campaign Analytics

> **In short:** I unified prospect and campaign data from four industries into one model and a Power BI dashboard that shows who to contact next and which campaigns engage best.

**Skills shown:** Python, pandas, ETL, data modeling, Power BI, marketing analytics.

## Key Metrics
| Contacts | Industries | Open Rate | Click Rate | Reply Rate |
|:---:|:---:|:---:|:---:|:---:|
| 203 | 4 | 58% | 38% | 14% |

Engagement rates cover 74 sends across the newsletter and three New Clients campaigns.

## Campaign Performance
| Campaign | Sends | Open Rate | Click Rate | Reply Rate |
|:---|---:|---:|---:|---:|
| Q3 Newsletter | 40 | 50% | 25% | 13% |
| New Clients Fashion | 10 | 60% | 50% | 20% |
| New Clients Beauty | 12 | 75% | 58% | 8% |
| New Clients Wellness | 12 | 67% | 50% | 17% |

## Key Insights
1. **Targeted campaigns outperform the newsletter** in open and click rates.
2. **Beauty drives the most attention**, with a 75% open rate and a 58% click rate.
3. **Fashion drives the most conversation**, with a 20% reply rate.
4. **The pipeline has room to grow:** 24% of contacts are clients and 32% are being approached.
5. **Beauty is the most mature segment**, with 36% of its original prospect list already clients.
6. **Data validation is a clear opportunity:** 22% of contacts are flagged as Bad Data.

## Recommendations
1. Prioritize targeted New Clients campaigns over general sends.
2. Move contacts who click or reply into Impact Player campaigns.
3. Validate contact data before each send.
4. Follow up with the contacts in the Approaching stage.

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
