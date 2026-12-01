<!-- =========================== HEADER =========================== -->

<p align="center">
  <img width="100%" alt="Arpit Verma — Data Engineer"
    src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:080E1A,45:16344A,100:117D79&text=Arpit%20Verma&fontSize=60&fontColor=F0FDFA&fontAlignY=38&desc=DATA%20ENGINEERING%20%20%2F%20%20ANALYTICS%20%20%2F%20%20DATA%20SCIENCE&descSize=15&descAlignY=60&animation=fadeIn&section=header" />
</p>

<p align="center">
  <img width="100%" alt="I build data pipelines, investigate mismatches, and turn records into reports."
    src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&duration=3000&pause=1100&color=5EEAD4&background=0D1523&center=true&vCenter=true&width=900&height=66&lines=%24+whoami+%E2%86%92+Data+Engineer+at+Bluecopa;%24+inspect+%E2%86%92+Which+records+explain+the+gap%3F;%24+build+%E2%86%92+From+raw+tables+to+Power+BI;%24+learn+%E2%86%92+Python%2C+cloud+and+data+science" />
</p>

<p align="center">
  <a href="#about"><img alt="About Arpit" src="https://img.shields.io/badge/About-142B39?style=for-the-badge" /></a>
  <a href="#projects"><img alt="Explore projects" src="https://img.shields.io/badge/Projects-164443?style=for-the-badge" /></a>
  <a href="#sql-puzzle"><img alt="Try the SQL puzzle" src="https://img.shields.io/badge/SQL_Puzzle-302943?style=for-the-badge" /></a>
  <a href="#activity"><img alt="View GitHub activity" src="https://img.shields.io/badge/Activity-16364C?style=for-the-badge" /></a>
  <a href="#connect"><img alt="Contact Arpit" src="https://img.shields.io/badge/Connect-164443?style=for-the-badge" /></a>
</p>

<a id="about"></a>

## 👨‍💻 Meet the engineer

<img align="right" width="30%" alt="Animated character writing code at a desk"
  src="https://cdn.dribbble.com/users/1162077/screenshots/3848914/programmer.gif" />

I’m **Arpit Verma**, a **Data Engineer at Bluecopa** in India. A question I enjoy answering is deceptively simple: *the export finished successfully, so why does the dashboard show a different total?*

- **At work** · I use SQL to reconcile records, validate exports, and investigate how data moves through ETL pipelines and triggers.
- **In my portfolio** · I build dashboards that let someone move from a headline KPI to the categories, branches, or records behind it.
- **Currently learning** · Python, Pandas, and cloud data engineering with GCP and Azure.
- **Off screen** · You’ll usually find me cycling, running, or reading.

<br clear="right" />

---

## 🗺️ How I follow a number

Say a retail dashboard shows a sudden drop in profit. Before explaining the trend, I want to know whether the underlying records arrived correctly. Here’s how I approach it.

```mermaid
flowchart TD
    A["Source transactions"] --> B["Clean types and confirm row grain"]
    B --> C["Compare source and export"]
    C --> D{"Do keys and totals match?"}
    D -->|No| E["Inspect missing IDs and amount differences"]
    E --> B
    D -->|Yes| F["Build the reporting table"]
    F --> G["Power BI: margin by category"]
    F --> H["Python: explore unusual records"]

    classDef source fill:#132638,stroke:#7DD3FC,color:#E7F5FF
    classDef check fill:#182F33,stroke:#5EEAD4,color:#E6FFFA
    classDef issue fill:#30233C,stroke:#C4B5FD,color:#F5F0FF
    class A,B,F source
    class C,D,G,H check
    class E issue
```

<a id="projects"></a>

## 📂 Project explorer

Open a case to see the question, the method, and what to look for in the result.

<details open>
<summary><strong>📊 Analytics · Dynamic Retail Dashboard</strong></summary>

### Which categories sell the most, and which keep the most profit?

I built an Excel dashboard that tracks **sales, profit, quantity, orders, and profit margin**. Power Query prepares the data for refresh, and pivot charts let the reader move between country, category, and year.

| Dashboard view | What to investigate |
| --- | --- |
| Sales and profit by category | Does the sales leader also deliver the most profit? |
| Top and bottom subcategories | Which products deserve a closer margin review? |
| Yearly sales trend | Does a category’s performance hold across years? |

**Try it:** Pick one year, identify the sales leader, and then compare its margin with the other categories.

[Open the Dynamic Retail Dashboard repository →](https://github.com/arpitverma90/Dynamic-Retail-Dashboard)

</details>

<details>
<summary><strong>🏭 Engineering · Novatech Manufacturing Analytics</strong></summary>

### How do you connect reporting across a manufacturing business?

I’m building a portfolio project for a fictional manufacturer with **10 schemas and 112 tables**. The engineering challenge is deciding what one row represents in each table and which relationships are safe to use in a report.

For example, joining one order to several order lines can repeat an order-level amount. A grand total can look plausible even when the join has multiplied it. That’s the kind of issue I want my validation checks to catch.

**Working stack:** PostgreSQL · SQL · Python · Pandas · Power BI

</details>

<details>
<summary><strong>🎓 Business Intelligence · Placement Dashboard</strong></summary>

### What does the highest salary package leave out?

My Power BI placement dashboard brings together **placement rate, branch, degree, company hiring, and salary bands**. A reader can drill into a branch and compare its highest offer with the distribution of offers across students.

**A question to try:** If one branch has the highest package, does it also have the highest percentage of students placed?

**Working stack:** Power BI · DAX · Slicers · Drilldowns

</details>

<details>
<summary><strong>🧪 Data Science · Classification Baseline in Excel</strong></summary>

### What can one feature tell us, and where does it fail?

I built a simple classification experiment using the last letter of a name and the recorded labels in a sample dataset. I used a **stratified 70/30 split**, estimated letter frequencies on the training set, and evaluated the resulting rule on held-out rows.

**What I examined:** accuracy, precision, recall, and F1. Breaking errors down by class made it easier to see patterns that an overall accuracy score could hide. The experiment concerns patterns in the sample, with limited value for identifying individuals.

**Working stack:** Excel · Pivot tables · Lookup formulas · Classification metrics

</details>

<a id="sql-puzzle"></a>

## 🕵️ Can you spot the reconciliation bug?

A source system and its export both report **₹1,000**. The row counts match, too. Would you sign off? Here’s a small example you can check by eye.

| Order ID | Source amount | Export amount |
| :--- | ---: | ---: |
| A101 | ₹400 | ₹400 |
| A102 | ₹350 | ₹250 |
| A103 | ₹250 | ₹350 |
| **Total** | **₹1,000** | **₹1,000** |

<details>
<summary><strong>🔍 Reveal the finding and the PostgreSQL check</strong></summary>

The export understates **A102 by ₹100** and overstates **A103 by ₹100**. Those errors cancel out in the grand total. Checking each order reveals both.

This query assumes one row per order in each input and a non-null order ID. A full outer join also catches an order that exists on only one side.

```sql
SELECT
    COALESCE(s.order_id, e.order_id) AS order_id,
    s.amount AS source_amount,
    e.amount AS export_amount,
    e.amount - s.amount AS difference
FROM source_orders AS s
FULL OUTER JOIN exported_orders AS e
    ON e.order_id = s.order_id
WHERE s.order_id IS NULL
   OR e.order_id IS NULL
   OR s.amount IS DISTINCT FROM e.amount
ORDER BY order_id;
```

| Order ID | Source | Export | Difference |
| :--- | ---: | ---: | ---: |
| A102 | 350 | 250 | -100 |
| A103 | 250 | 350 | +100 |

</details>

## 🧰 Tools at my desk

| Area | Toolkit | How I use it |
| --- | --- | --- |
| **Data engineering** | SQL · PostgreSQL | Reconciliation, joins, window functions, and export validation |
| **Business intelligence** | Power BI · DAX | KPI definitions, filter context, drilldowns, and report design |
| **Data preparation** | Excel · Power Query | Repeatable transformations, pivot analysis, and refreshable reports |
| **Programming** | Python · Pandas | Exploring datasets and practicing reusable validation checks |
| **Cloud learning** | GCP · Azure | Studying ingestion, storage, and scheduled transformations |

<a id="activity"></a>

## 📈 GitHub activity

<p align="center">
  <a href="https://github.com/arpitverma90?tab=overview">
    <img width="100%"
      src="https://github-readme-activity-graph.vercel.app/graph?username=arpitverma90&bg_color=0D1523&color=A7C5D8&line=5EEAD4&point=C4B5FD&area=true&area_color=17615F&hide_border=true&custom_title=Arpit%27s%20Contribution%20Activity"
      alt="Line chart of Arpit Verma's recent GitHub contribution activity. Open the chart to view his GitHub overview." />
  </a>
</p>

<p align="center">
  <a href="https://github.com/arpitverma90?tab=repositories">Browse my repositories →</a>
</p>

<a id="connect"></a>

## 🤝 Connect with me

If you’re working on a pipeline, debugging a reconciliation issue, or building a dashboard, I’d enjoy hearing what you’re trying to solve.

<p align="center">
  <a href="https://www.linkedin.com/in/arpit-verma-96510524b/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect_with_Arpit-0A66C2?style=for-the-badge" alt="Connect with Arpit on LinkedIn" />
  </a>
  <a href="mailto:vermaarp2361@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-Say_hello-163C3A?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Arpit Verma" />
  </a>
</p>

<p align="center">
  <img width="100%" alt=""
    src="https://capsule-render.vercel.app/api?type=waving&height=95&section=footer&color=0:080E1A,45:16344A,100:117D79" />
</p>
