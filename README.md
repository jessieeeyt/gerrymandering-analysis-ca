# Re-running California's 2024 Election on the Prop 50 Map

**[View the dashboard](https://jessieeeyt.github.io/gerrymandering-analysis-ca/project.html)**

## Question
In 2025, California's Prop 50 replaced the state's congressional map with a
new one (AB 604). If the 2024 U.S. House election had been held on the new
map, with the same voters, would it give one party more advantage?

## Data
- 2024 general election results by precinct (Statewide Database, UC Berkeley)
  and by congressional district (California Secretary of State)
- Precinct, 2024 district and AB 604 district boundary shapefiles

## Methods
- Cleaned precinct-level vote data in R (dplyr): masked values, column types,
  unassigned precincts
- Measured partisan advantage with the mean-median difference and the
  efficiency gap
- Moved votes from precincts onto the new districts using area-weighted
  spatial interpolation (sf), keeping 99.9998% of the 15 million votes
- Built an interactive Quarto dashboard with maps, value boxes and tables

## Findings
| | 2024 map | AB 604 map (re-run) |
|---|---|---|
| Democrat seats (of 52) | 43 | **46** |
| Republican seats | 9 | **6** |
| Efficiency gap (favoring R) | −9.2% | **−17.8%** |
| Mean-median | +1.5% | −2.8% |

- With the same votes, the new map gives Democrats **3 more seats**.
- The efficiency gap (a measure of how many votes each party "wastes")
  almost doubles in Democrats' favor.
- The new map splits Republican voters across 23 districts where they get
  40–50% of the vote and narrowly lose (up from 15), which is known as
  **cracking**.
- The mean-median moves the other way, which shows that no single measure
  tells the whole story.

**Assumptions:** same voters, candidates and turnout under the new lines;
voters spread evenly within each precinct.

## Tools
R · Quarto · dplyr · sf · ggplot2 · gt

*Built for STAT 133 (Concepts in Computing with Data) at UC Berkeley, Fall 2026.*
