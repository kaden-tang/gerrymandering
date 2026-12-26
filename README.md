## About the Project
This is a data analysis project investigating the effects of California redistricting (Assembly Bill 604) on election outcomes. It compares outcomes for Congressional Districts during the 2024 general election under the pre-redistricting (2024) and post-redistricting Congressional maps. This project was completed as part of UC Berkeley's STAT 133 Course ([project description](https://stat133.berkeley.edu/fall-2026/projects/4-gerrymandering/project.html))

## Project Structure

### Data
Data was obtained from the [Statewide Database](https://statewidedatabase.org/d20/g24.html), California's redistricting database.

Relevant files include:
- [state_g24_sov_data_by_g24_srprec.csv](data/state_g24_sov_data_by_g24_srprec.csv): Contest results in a geographical location, designated by county and SR precinct
- [g24-results-by-district.xlsx](data/g24-results-by-district.xlsx): Congressional contest results in each district, broken down by county.

### Source Code
[project.qmd](project.qmd): Quarto document containing R code for data analysis.

### Output
[project.html](project.html) Dashboard illustrating final results, exploratory data analysis, and data cleaning.

## Methodology
### District Vote Counts
Obtain congressional vote counts for each SR precinct. For each congressional map:
- For each congressional district, identify all SR precincts that overlap. 
- Calculate congressional vote counts within each overlapping region, and sum these values across all overlapping regions to get congressional vote counts for that district. 
- To obtain vote counts in overlapping regions, we assume that a precinct's votes are distributed uniformly with respect to its area (area-weighted interpolation) and multiply the number of votes in a precinct with the proportion of that precinct which overlaps with the district.

### Comparing Maps
- Seats by party: Number of seats won by Democratic and Republican parties
- Mean-median gap: For a political party, the difference between mean and median number of votes won by that party in each district. Higher value suggests packing (packing many voters for a party into a few districts), while lower value suggests cracking (spreading voters out across districts).
- Efficiency score: Difference in wasted votes for each party, divided by total number of votes across all districts. For a single district, # wasted votes equals # votes - (# total votes - 1) for winning party, and # votes for losing party. Higher magnitude suggests that one party is favored much more.

## Results
Under the AB 604 map, (i) Democratic Party would have won 4 additional seats in the House of Representatives; (ii) decrease in mean-median score; and (iii) increase in efficiency gap, suggesting that a larger proportion of wasted votes are Republican. Based on this data, it seems that Prop 50 would achieve its goal of increasing democratic representation in Congress.

## Limitations
Statewide Database excludes Congressional vote counts for precincts with fewer than 10 voters due to privacy concerns, resulting in underestimates of district vote counts. Computing district vote counts relies on area-weighted interpolation, which may not be accurate in districts where population is heavily concentrated in certain areas, or where demographics differ throughout the district.