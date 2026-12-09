# Marketing Funnel & Conversion Performance Analysis

Task 3 submission: analysis of 200,000 marketing campaigns (2021) to find where users drop off in the funnel and how to improve conversions.

## Live dashboard
[Open the dashboard](PASTE-YOUR-LINK-HERE)

## Key findings
- Funnel: Impressions → Clicks → Conversions. 90% of impressions never click, and 92% of clicks never convert.
- Only 0.8% of impressions end in a conversion, at about $284 per conversion.
- All channels, campaign types and segments perform within about 1% of each other, so no channel is a clear winner.
- Recommendation: improve CTR and post-click conversion with A/B tests. A 10% lift in either adds about 880K conversions at no extra spend.

## What the dashboard includes
- Filters for channel, campaign type and month range
- Funnel with drop-off percentages
- Channel comparison, monthly trend, and channel × campaign type heatmap
- Audience, segment, location, language, company and duration breakdowns
- Opportunity simulator and data-driven recommendations

## Method
- Cleaned data: converted Acquisition_Cost from text to numbers; checked for nulls, duplicates and invalid rows (none found)
- Conversions = Clicks × Conversion_Rate
- Aggregated 200,000 rows into 360 channel × type × month groups with pandas
- Built the interactive dashboard in HTML and JavaScript
**
- > Completed as part of the Future Interns data analytics internship.**
**
## Limitations
The dataset has no lead stages (MQL, SQL), so the funnel uses impressions, clicks and conversions. Uniform results across segments suggest simulated data.

## Tools
Python, pandas, JavaScript, HTML/CSS
