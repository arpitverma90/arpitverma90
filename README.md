<!-- ======================== ANIMATED HEADER ======================== -->

<p align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,55:123047,100:146C70&height=210&section=header&text=Arpit%20Verma&fontColor=F0F6FC&fontSize=56&fontAlignY=40&desc=DATA%20ENGINEERING%20%2F%20ANALYTICS%20%2F%20DATA%20SCIENCE&descSize=15&descAlignY=62&animation=fadeIn"
    width="100%"
    alt="Arpit Verma | Data Engineering, Analytics and Data Science"
  />
</p>

<p align="center">
  <img
    src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&duration=3000&pause=1000&color=5EEAD4&background=0D1117&center=true&vCenter=true&width=760&height=58&lines=SELECT+%2A+FROM+my_data_journey%3B;Trace+the+records.+Reconcile+the+totals.;Build+the+pipeline.+Explain+the+numbers.;Test+the+baseline.+Measure+the+errors."
    width="100%"
    alt="Trace the records. Reconcile the totals. Build the pipeline. Explain the numbers. Test the baseline. Measure the errors."
  />
</p>

<h3 align="center">Data Engineer at Bluecopa · India</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/arpit-verma-96510524b/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square" alt="Connect on LinkedIn" /></a>
  <a href="mailto:vermaarp2361@gmail.com"><img src="https://img.shields.io/badge/Email-Arpit-146C70?style=flat-square&logo=gmail&logoColor=white" alt="Email Arpit" /></a>
  <a href="https://github.com/arpitverma90?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-252D38?style=flat-square&logo=github&logoColor=white" alt="Browse my repositories" /></a>
</p>

---

## 👋 Behind the queries

I’m Arpit. At **Bluecopa**, I work on SQL reconciliation, data exports, ETL triggers, and pipeline configuration. One question connects a lot of my work: **when two totals disagree, which records explain the difference?**

That curiosity carries into my projects. In Excel and Power BI, I build dashboards that let someone follow a number back to its source. In data science, I’m interested in what a simple baseline can teach me before I try a more complex model.

Away from the keyboard, I enjoy **cycling, running, and reading**.

## 🔀 Follow the data

| Track | A question I work on | Tools I reach for |
| :--- | :--- | :--- |
| **Data Engineering** | Did every expected record reach the export, and do the totals reconcile? | SQL, PostgreSQL, ETL/ELT |
| **Data Analytics** | Which categories contribute the most profit, and does the answer change by year? | Power BI, DAX, Excel, Power Query |
| **Data Science** | How well does a simple rule perform on records it has never seen? | Python, Pandas, Excel, classification metrics |

## 🧰 My toolkit

<p>
  <img src="https://img.shields.io/badge/SQL-132B3A?style=for-the-badge&logo=postgresql&logoColor=7DD3FC" alt="SQL" />
  <img src="https://img.shields.io/badge/PostgreSQL-132B3A?style=for-the-badge&logo=postgresql&logoColor=7DD3FC" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Power_BI-302A17?style=for-the-badge&logo=powerbi&logoColor=FACC15" alt="Power BI" />
  <img src="https://img.shields.io/badge/DAX-302A17?style=for-the-badge" alt="DAX" />
  <img src="https://img.shields.io/badge/Excel-12332E?style=for-the-badge" alt="Excel" />
  <img src="https://img.shields.io/badge/Power_Query-12332E?style=for-the-badge" alt="Power Query" />
  <img src="https://img.shields.io/badge/Python-18243A?style=for-the-badge&logo=python&logoColor=93C5FD" alt="Python" />
  <img src="https://img.shields.io/badge/Pandas-292039?style=for-the-badge&logo=pandas&logoColor=D8B4FE" alt="Pandas" />
  <img src="https://img.shields.io/badge/Git-30211E?style=for-the-badge&logo=git&logoColor=FB923C" alt="Git" />
</p>

## 📂 Project notebook

<details open>
<summary><strong>📊 Dynamic Retail Dashboard · Excel and Power Query</strong></summary>

**Question:** Which product categories bring in revenue, and which ones actually deliver profit?

I built an Excel dashboard that brings sales, profit, order volume, and margin into one view. Power Query prepares the data for refresh. Pivot charts let the reader explore yearly trends, compare countries, and inspect the top and bottom subcategories.

**Try this:** Start with the highest-selling category, then compare its profit margin with the others. The two rankings answer different business questions.

[Explore the Dynamic Retail Dashboard →](https://github.com/arpitverma90/Dynamic-Retail-Dashboard)

</details>

<details>
<summary><strong>🏭 Novatech Global Industries · Manufacturing data engineering</strong></summary>

**Question:** How do you structure manufacturing data so that different departments can report on the same business?

I’m developing a portfolio project for a fictional manufacturer. It spans **10 schemas and 112 tables**. My focus is on how the tables relate, how synthetic records fit the model, and how to validate the data before using it in Power BI.

**Stack:** PostgreSQL · SQL · Python · Pandas · Power BI

</details>

<details>
<summary><strong>🎓 Placement Dashboard · Power BI and DAX</strong></summary>

**Question:** Which branches have the highest placement rates, and how are salary packages distributed?

I built a Power BI report with placement percentage, company-wise hiring, salary bands, and branch-level drilldowns. Looking at the package distribution alongside the highest offer gives a clearer picture of student outcomes.

**Stack:** Power BI · DAX · Interactive reporting

</details>

<details>
<summary><strong>🧪 Classification baseline · An Excel experiment</strong></summary>

**Question:** How much predictive information does a single feature carry in a sample dataset?

I used the last letter of a name to predict a recorded dataset label. I estimated letter frequencies on a stratified training split, then evaluated the rule on held-out rows using **precision, recall, F1, and accuracy**. The project explores the limits of a simple classifier and how its errors vary across classes.

**Stack:** Excel · Pivot tables · Lookup formulas · Model evaluation

</details>

## 🔎 A query from my workbench

A simplified version of a reconciliation check I use: compare source and export totals at the same level, and keep IDs that appear on only one side.

~~~sql
WITH source_totals AS (
    SELECT order_id, SUM(amount) AS total
    FROM source_orders
    GROUP BY order_id
),
export_totals AS (
    SELECT order_id, SUM(amount) AS total
    FROM exported_orders
    GROUP BY order_id
)
SELECT
    COALESCE(s.order_id, e.order_id) AS order_id,
    s.total AS source_total,
    e.total AS export_total,
    CASE
        WHEN s.order_id IS NULL THEN 'Only in export'
        WHEN e.order_id IS NULL THEN 'Missing from export'
        ELSE 'Amount mismatch'
    END AS finding
FROM source_totals AS s
FULL OUTER JOIN export_totals AS e USING (order_id)
WHERE s.order_id IS NULL
   OR e.order_id IS NULL
   OR s.total IS DISTINCT FROM e.total;
~~~

## 🌱 What I’m learning

- **Python and Pandas** — turning repeatable data checks into reusable functions.
- **GCP and Azure** — learning how ingestion, storage, and scheduled transformations fit together.
- **Data science** — comparing baselines, choosing evaluation metrics, and investigating the rows a model gets wrong.

---

<p align="center">
  <strong>Working on a pipeline, dashboard, or SQL puzzle?</strong><br />
  <a href="https://www.linkedin.com/in/arpit-verma-96510524b/">Let’s talk data on LinkedIn ↗</a>
</p>

<p align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:146C70,55:123047,100:0D1117&height=85&section=footer"
    width="100%"
    alt=""
  />
</p>
