# Data dictionary

File: `lns-awards-invented.csv`. 64 awards. **Every row is invented.** It is not MIT data. Data as of December 30, 2026.

Every page, report and forecast about money reads from this list.

## Columns

| Column | Type | Meaning | Source |
|---|---|---|---|
| award_id | Text | A01 to A64. One row for each award | Made up |
| area | Text | One of six research areas | Made up |
| sponsor | Text | Kind of sponsor, never a real award | Made up |
| yearly_plan_k | Dollars, thousands | Planned spending this fiscal year | Made up, sized to about $30 million in all |
| award_size_k | Dollars, thousands | The whole award | Made up |
| spent_k | Dollars, thousands | Spent since the start | Made up |
| promised_k | Dollars, thousands | Ordered or agreed, not yet paid | Made up |
| monthly_k | Dollars, thousands | Usual spending in a month | Made up |
| end_date | Date | Last day of the award | Made up |
| forecast_k | Dollars, thousands | Spent, plus promised, plus monthly for the months left | Worked out by rule |
| difference_k | Dollars, thousands | Forecast less award size | Worked out by rule |
| people | Whole number | People mainly paid by the award | Made up |
| salary_certified | Yes or no | July to September, within 60 days | Made up |
| status | Text | Where the award goes, by one rule | Worked out by rule |

## Measures

| Measure | Count, out of | Goal | Act at or below | Owner | Now | Where the record would live (to confirm) | Read |
|---|---|---|---|---|---|---|---|
| Awards on plan | 58 of 64 awards are neither heading over nor leaving money unspent. | 95% | 92% | Finance Manager | 91% | MIT’s finance system, SAP | Monthly |
| Sponsor reports sent on time | 41 of 44 reports due since July. | 100% | 90% | Research administrators | 93% | MIT’s award system, Kuali Coeus | Weekly |
| Awards closed on time | 9 of 12 awards that ended this year. MIT allows 90 or 120 days, by sponsor. | 95% | 80% | Finance Manager | 75% | Sponsored Accounting’s closing notices | Monthly |
| Budget lines within plan | 6 of 7 spending lines are no more than 5% over. | 100% | 70% | Finance Manager | 86% | MIT’s finance system, SAP | Monthly |
| Staff within their weekly hours | 9 of 12 people. Over means more than 10% above their hours. | 100% | 75% | Director, Administration and Finance | 75% | Hours each person estimates | Weekly |
| Key tasks with a trained backup | 11 of 15 key tasks. | 100% | 65% | Human Resources Administrator | 73% | The office’s task list | Quarterly |
| Mid-year talks held | 11 of 12 office staff have talked about goals since July. | 90% | 75% | Director, Administration and Finance | 92% | The meeting calendar, never the notes | Monthly |
| Searches filled within 90 days | 8 of 11 searches closed since July. | 70% | 50% | Human Resources Administrator | 73% | MIT Human Resources’ search records | Monthly |
| Rooms with a checked record | 80 of 96 rooms compared with the list since July. | 100% | 75% | Administrative Assistant | 83% | The lab’s room list, beside MIT’s space records | Monthly |
| Safety findings closed within 30 days | 29 of 38 findings due since July. | 95% | 80% | Director, Administration and Finance | 76% | MIT safety inspection records | Weekly |
| Outside activity disclosures up to date | 156 of 165 faculty, researchers and postdocs. | 100% | 85% | Director, Administration and Finance | 95% | MIT’s disclosure system, yes or no only | Weekly |
| Required training complete | 384 of 400 people. | 95% | 85% | Human Resources Administrator | 96% | MIT’s training records | Weekly |
| Salary certified on time | 60 of 64 awards for July to September, within 60 days. | 100% | 90% | Finance Manager | 94% | MIT’s salary certification records | Quarterly |
| MIT changes shared within 10 working days | 7 of 8 changes since July. | 90% | 70% | Communications Coordinator | 88% | The lab’s list of MIT changes | Weekly |
| Staff meeting actions done by their date | 17 of 18 actions since July. | 90% | 75% | Director, Administration and Finance | 94% | The staff meeting action list | Weekly |
| Pay and personnel changes done in five days | 88 of 92 changes since July. | 95% | 85% | Human Resources Administrator | 96% | The office’s request list | Weekly |
