# Salla Call Center Dashboard

A Power BI dashboard I built to track how a call center handles its incoming calls across three projects, from February to April 2022.

The idea was simple: a supervisor should be able to open one page and know right away if the team is answering calls fast enough, how many customers hang up before anyone picks up, and which agents need support.

![Dashboard](images/dashboard.png)

## The data

The raw data came as three monthly CSV files (Feb, Mar, Apr), one row per day per agent. In total it covers:

- 267 daily records
- 3 projects (A, B, C)
- 16 agents
- around 1.74M offered calls

Each row has the forecasted calls, offered calls, handled calls, calls handled within the service threshold, abandoned calls, ASA and answer time.

## How I built it

**1. Loading the files**
Instead of importing each CSV on its own, I put them in one folder and used the Folder connector in Power Query. It combines all the files into one table, so adding a new month later only means dropping the file in the folder and hitting refresh.

**2. Cleaning**
Removed hidden files, kept the source file name so I can tell which month each row came from, and set the right data types for dates and numbers.

**3. Measures (DAX)**
I wrote four measures that are standard in call center reporting:

```DAX
Handling Ratio  = SUM('Sallah Project'[Calls Handled]) / SUM('Sallah Project'[Calls Offered])

Service Level   = SUM('Sallah Project'[Calls Handled With in Thrshold]) / SUM('Sallah Project'[Calls Offered])

Abandonment Rate = SUM('Sallah Project'[Calls Abandon]) / SUM('Sallah Project'[Calls Offered])

Efficiency      = [Service Level] * [Handling Ratio]
```

Efficiency combines the two: an agent can answer almost every call but still be slow, so multiplying both gives a fairer single number.

**4. The report**
Two pages:

- **Home**: a landing page with the Salla branding and a button that takes you to the dashboard
- **Dashboard**: KPI cards (Service Level, Handling Ratio, Abandonment Rate, ASA), ASA by month, ASA by agent, and efficiency split by project

You can filter by month, project and agent, and there's a reset button that clears all filters in one click.

## What the numbers say

- Overall, the center handled **98.7%** of offered calls, with a **91.1%** service level and only **1.3%** abandonment.
- **March was the hardest month.** Call volume almost doubled compared to February (876K vs 446K), and service level dropped to 87% while abandonment went up to 2.2%. By April things were back to normal (95.5% service level).
- **Project C** had the best efficiency (94%), but it's also by far the smallest project. **Project B** carried the most calls and had the lowest efficiency (88.8%).
- On the agent side, there's a clear gap. Laila, Sara, Mona and Ali all have efficiency above 97%, while Youssef and Dina are around 75–76% with the slowest answer times. That's where coaching would make the biggest difference.
- Forecasted calls (2.44M) were a lot higher than what actually came in (1.74M), so the forecasting model is overestimating by roughly 40%, which probably means overstaffing on some days.

## Tools

- Power BI Desktop
- Power Query (Folder connector)
- DAX

## Files

| File | What it is |
|---|---|
| `Salla Call Center Dashboard.pbix` | The Power BI report |
| `images/` | Screenshots of the dashboard |

To open it, download the `.pbix` file and open it in Power BI Desktop (free).

---

Feel free to reach out if you have any feedback or questions.
