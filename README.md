# US Salary Ranker

**Live site:** https://cathykam2006.github.io/us-salary-ranker/

Enter your pay and see what share of workers you out-earn: in the whole US or in any state, optionally narrowed by gender, age and industry. A bar list shows where the same pay would rank in every state.

A single static page (`index.html`). There's no build step and no dependencies beyond a Google Font.

## Data

- **State pay:** U.S. Bureau of Labor Statistics, Occupational Employment and Wage Statistics (OEWS), May 2025, all occupations, released May 15, 2026. It gives each state's median, mean and job count, plus exact national 10th/25th/50th/75th/90th percentiles.
- **Gender and age:** BLS Current Population Survey (CPS), Usual Weekly Earnings, third quarter 2026, released October 21, 2026 (tables 3 and 5).
- **Industry:** CPS 2025 annual averages from the Union Members release (tables 3 and 4), released January 2026.

## Method

- **National:** exact. It interpolates between the published BLS percentiles on a normal-quantile scale.
- **States:** estimated. Each state uses the national curve's shape, centred on the state's median and stretched to match its own mean-to-median gap.
- **Gender, age and industry filters:** each filter shifts the state's curve by that group's gap from all workers nationally. Group sizes are the group's national share applied to the state's job count, and combined filters are treated as independent.
- **Full-time only:** the CPS figures cover full-time wage and salary workers.

These are estimates, not official BLS percentiles for subgroups within states.
