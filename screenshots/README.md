# Project Screenshots

Proof screenshots taken while building the Medicaid Access Monitor, in order:

- **Steps 01–04:** the Excel reporting workbook (`excel/Medicaid_Access_Reporting.xlsx`)
- **Steps 05–06:** the SQL query pack running in DuckDB (`sql/`)
- **Steps 07–09:** the live Streamlit dashboard ([medicaid-access-monitor.streamlit.app](https://medicaid-access-monitor.streamlit.app/))
- **Steps 10–11:** the finished GitHub README

All numbers are real public CMS data for March 2023 – July 2024 (50 states + DC).

### Step 01: Excel matches Python on every control total

![Step 01](01_project_step.png)

The `Reconciliation` tab of the Excel workbook. Each row recalculates one number in Excel and places it next to the same number produced by the Python cleaning script (`python/clean_data.py`). All seven checks show a difference of **0** and a status of **PASS**:

- 867 state-months (50 states + DC, 17 months each)
- 154,681,330 total calls
- 849 months with call volume reported and 850 with wait time reported
- 1,486,514,813 total enrollment (sum of all months)
- 28,472,216 abandoned calls
- One single-cell spot check: Florida, July 2023 = 2,531,455 calls

This proves the workbook loaded the cleaned data completely and does the math the same way Python does.

### Step 02: State scorecard ranks every state by a risk score

![Step 02](02_project_step.png)

The `State_Scorecard` tab. One row per state with its region, peer group (Large or Other), total calls, call-weighted average wait, call-weighted abandonment rate, peak monthly wait, the number of months with a wait over 15 minutes, a 0–100 risk score and a rank (1 = worst access). Color scales run from green (good) to red (bad), so problem states stand out at a glance.

The box at the top right lists the 10 worst states: Missouri (100), Montana (96), Florida (93), Rhode Island (91), Illinois (89), New Mexico (88), Hawaii and Nevada (tied at 87), Utah (85) and Oregon (81). Florida waited more than 15 minutes in all 17 months. South Dakota's row is blank on purpose: it has no Medicaid call center, so it is left out of the ranking instead of being scored as zero.

### Step 03: Florida Spotlight in Excel

![Step 03](03_project_step.png)

The `Florida_Spotlight` tab. The table lists all 17 months with Florida's average wait and abandonment rate next to the national average and the average of the other large states (the peer group). The line chart shows the gap: Florida's wait (blue) stays far above the national line (orange) and the peer line (green) in every month, peaking at 42 minutes in November 2023.

The text box under the chart states the finding: Florida callers waited about **31 minutes** on average, roughly twice the national average (14.4) and five times the other large states (6.3). More than a third of Florida calls (**37%, about 13.4 million**) were abandoned before reaching anyone, versus 18% nationally.

### Step 04: National trend PivotTable, PivotChart and region slicer

![Step 04](04_project_step.png)

The `National_Trend` tab. A PivotTable groups every state by month and shows the national wait time and abandonment rate, both weighted by call volume through calculated fields so large states count more than small ones. The Grand Total row gives the 17-month figures: **14.4 minutes** and **18.4%**.

The PivotChart plots both lines on two axes (minutes on the left, percent on the right). The worst month was July 2023 (20.2-minute wait, 22.6% abandoned), and by June 2024 the wait had dropped to 9.1 minutes. The `region` slicer (Midwest, Northeast, South, West) filters the table and chart to any mix of regions with one click.

### Step 05: SQL query pack running in DuckDB (Q01–Q04)

![Step 05](05_project_step.png)

Terminal output from `python python/run_sql.py`, which runs the queries in `sql/queries.sql` against the cleaned data with DuckDB and saves every result to `sql/results/`. Most queries answer one of the questions in the project charter.

- **Q01, control totals:** 867 state-months, 154,681,330 calls, 849 months with volume, 850 with wait and 28,472,216 abandoned calls. These are the same numbers Python and Excel produced in Step 01, so all three tools agree.
- **Q02, national trend:** weighted wait and abandonment rate for each of the 17 months. It matches the Excel pivot in Step 04.
- **Q03, longest waits:** the 10 states with the highest weighted wait over all 17 months, led by Missouri (39.3 min), New Mexico (35.0) and Idaho (34.7). Florida (30.8) is 6th.
- **Q04, most hang-ups:** the 10 states with the highest weighted abandonment rate, led by Missouri (51.7%), Montana (41.0%) and Florida (37.4%).

### Step 06: SQL query pack, continued (Q07–Q11)

![Step 06](06_project_step.png)

More results from the same run (every query's full result is saved in `sql/results/`):

- **Q07, Florida's monthly rank:** uses the window function `RANK()` to place Florida among the 50 reporting states every month. Florida was between 2nd and 8th worst in every month, and 2nd worst in April and November 2023.
- **Q08, calls vs renewals:** the national monthly correlation between call volume and renewals due is **0.94** over 17 months, so calls rose and fell with the renewal workload.
- **Q09, phone access vs paperwork terminations:** the state-level correlation between abandonment rate and procedural terminations is **0.13** across 50 states, only a weak link.
- **Q10, most improved:** compares each state's peak monthly wait with its average over the last 3 months. Maine fell from 44 to 5.7 minutes (38.3 minutes better), Idaho from 56 to 18.7, and New Mexico and Oklahoma improved by 36.3 minutes each.
- **Q11, calls per 1,000 enrollees:** a fair way to compare states of very different sizes. Florida had the heaviest call load at **486.7** calls per 1,000 enrollees per month, well ahead of Utah (313.5) and North Dakota (290.7).

### Step 07: Live dashboard, State Ranking page

![Step 07](07_project_step.png)

The State Ranking page of the Streamlit dashboard (`dashboard/app.py`). The table ranks every reporting state by risk score (1 = worst access) with total calls, weighted wait, share of callers who hung up, peak wait and months over 15 minutes. The risk-score column gets darker purple as risk rises. The bar chart on the right shows the top 10 worst states, and the "How the risk score works" box explains the score in plain words: half is based on weighted wait and half on the share of callers who hung up, each compared with the other states (0 = best, 100 = worst).

The sidebar holds the page menu and the filters (month range and region). The ranking matches the Excel scorecard in Step 02.

### Step 08: Live dashboard, Florida Spotlight page

![Step 08](08_project_step.png)

The Florida Spotlight page compares Florida with the national average and with the other large states (TX, CA, NY, GA, PA). Four KPI cards give the headline numbers:

- **#3** worst of 50 reporting states
- **30.8-minute** average wait (national 14.4, peers 6.3)
- **37%** of callers hung up (13.4 million calls)
- **23%** of all U.S. Medicaid call-center calls (35.8 million)

Two line charts follow Florida, the nation and the peers month by month, one for wait time and one for the share of callers who hung up. A "What this means" box states the finding in one sentence. The numbers match the Excel Florida_Spotlight tab in Step 03.

### Step 09: Live dashboard, Access Overview page

![Step 09](09_project_step.png)

The dashboard's home page, open in Chrome at the public link [medicaid-access-monitor.streamlit.app](https://medicaid-access-monitor.streamlit.app/). The U.S. map colors each state by average wait on hold (weighted by calls), in seven bands from under 5 minutes to 30+ minutes. Hovering over a state shows its numbers: here Kansas, with a 4.9-minute wait, 8.2% hung up and rank 27. South Dakota is blank because it has no call center data.

The "At a glance" cards show **154.7M** total calls from 50 reporting states, a **14.4-minute** average wait, **18.4%** of callers hung up (28.5M calls abandoned), and the worst-access list starting with Missouri, Montana and Florida. Below the map, a national trend chart tracks weighted wait and hang-up rate by month. All four regions are selected in the sidebar filter.

### Step 10: GitHub README, key findings

![Step 10](10_project_step.png)

The top of the project README on GitHub, right under the live dashboard link. "Key findings" states the results in plain language:

- Florida ranked 3rd worst of 50 reporting states, behind Missouri and Montana.
- Florida callers waited about 31 minutes, 2× the national average and 5× the other large states, and over 15 minutes in all 17 months.
- 37% of Florida callers hung up, about 13.4 million calls.
- Florida handled 23% of all U.S. Medicaid call-center calls and had the highest call load (486.7 calls per 1,000 enrollees per month).
- The worst national month was July 2023, and call volume rose and fell with renewals (correlation 0.94).
- Recovery is possible: Maine, Idaho and Oklahoma cut their waits by 30+ minutes from their peaks.

"The story in brief" explains the Medicaid unwinding in one paragraph, and "What I built" starts the table of deliverables.

### Step 11: GitHub README, deliverables and proof the numbers match

![Step 11](11_project_step.png)

The README file view on the `main` branch. The "What I built" table lists every deliverable with a link and a green check: the Python cleaning pipeline (12 quality checks, a 417-entry exceptions log, CAA vs PI reconciliation), the data quality report, the Excel reporting engine, the SQL query pack, the interactive dashboard with its live link, the findings memo, the rollout simulation (clearly labeled as a simulation), the executive briefing and the learning log. This screenshot was taken before the CX & SLA compliance module was added; the current README lists 10 deliverables and 19 SQL queries.

Below the table, "How I made sure the numbers are right" opens with the control-total table: 867 state-months and 154,681,330 total calls in Python, SQL and Excel alike.
