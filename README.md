<!-- ======================== ANIMATED HEADER ======================== -->

<p align="center">
  <img
    width="100%"
    src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:080E1A,50:15384A,100:117D79&text=Arpit%20Verma&fontSize=62&fontColor=F0FDFA&fontAlignY=38&desc=DATA%20ENGINEERING%20%20%2F%20%20ANALYTICS%20%20%2F%20%20DATA%20SCIENCE&descSize=15&descAlignY=60&animation=fadeIn&section=header"
    alt="Arpit Verma | Data Engineering, Analytics and Data Science"
  />
</p>

<p align="center">
  <img
    width="100%"
    src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1100&color=5EEAD4&background=0D1523&center=true&vCenter=true&width=850&height=62&lines=SELECT+%2A+FROM+arpit_verma%3B;Data+Engineer+at+Bluecopa;Tracing+records+from+source+to+dashboard;Exploring+Python%2C+cloud+and+data+science"
    alt="Data Engineer at Bluecopa. Tracing records from source to dashboard. Exploring Python, cloud and data science."
  />
</p>

<p align="center">
  <a href="#about"><img src="https://img.shields.io/badge/About-152C3A?style=for-the-badge" alt="About me" /></a>
  <a href="#projects"><img src="https://img.shields.io/badge/Projects-14504C?style=for-the-badge" alt="Explore projects" /></a>
  <a href="#dashboard"><img src="https://img.shields.io/badge/Dashboard-193C56?style=for-the-badge" alt="Portfolio dashboard" /></a>
  <a href="#puzzle"><img src="https://img.shields.io/badge/SQL_Puzzle-40304F?style=for-the-badge" alt="Try the SQL puzzle" /></a>
  <a href="#contact"><img src="https://img.shields.io/badge/Connect-14504C?style=for-the-badge" alt="Contact me" /></a>
</p>

<a id="about"></a>

## 👨‍💻 Behind the queries

<img
  align="right"
  width="29%"
  src="https://cdn.dribbble.com/users/1162077/screenshots/3848914/programmer.gif"
  alt="Animated character coding at a desk"
/>

I’m **Arpit Verma**, a **Data Engineer at Bluecopa** in India. One of my favorite problems starts with two reports that should agree. I use SQL to find the first point where the records diverge.

- **At Bluecopa** · I work on data reconciliation, export pipelines, ETL triggers, and robot configuration.
- **In analytics** · I use Power BI, DAX, Excel, and Power Query to explore sales, margins, and placement outcomes.
- **In data science** · I’m learning how to build a baseline, evaluate it on held-out data, and understand its errors.
- **Currently learning** · Python, Pandas, and cloud data engineering with GCP and Azure.
- **Away from the screen** · Cycling, running, and reading.

<br clear="right" />

<a id="dashboard"></a>

## 📡 Portfolio dashboard

<!-- PROFILE-DATA:START -->

[Explore my public repositories →](https://github.com/arpitverma90?tab=repositories)

<!-- PROFILE-DATA:END -->

## 📈 Contribution activity

<p align="center">
  <a href="https://github.com/arpitverma90?tab=overview">
    <img
      width="100%"
      src="https://github-readme-activity-graph.vercel.app/graph?username=arpitverma90&bg_color=0D1523&color=B8D3DF&line=5EEAD4&point=C4B5FD&area=true&area_color=185652&hide_border=true&custom_title=Arpit%27s%20GitHub%20Activity"
      alt="Arpit Verma's recent contribution activity. Select the chart to open the GitHub activity overview."
    />
  </a>
</p>

<a id="projects"></a>

## 📂 Project explorer

Select a project to explore the question, tools, and analysis.

<details open>
<summary><strong>📊 Dynamic Retail Dashboard · Excel and Power Query</strong></summary>

### Which products drive sales, and which actually drive profit?

I built an Excel dashboard that tracks **sales, profit, quantity, orders, and profit margin**. Power Query prepares the source data for refresh. Pivot charts let the reader move between country, category, subcategory, and year.

| View | Question it answers |
| --- | --- |
| Category sales and profit | Does the highest-selling category also generate the most profit? |
| Top and bottom subcategories | Which product groups deserve a closer margin review? |
| Yearly trend | Does a category’s performance hold across years? |

**Try it:** Pick a year, find the sales leader, then compare its profit margin with the runner-up.

[Open the Dynamic Retail Dashboard repository →](https://github.com/arpitverma90/Dynamic-Retail-Dashboard)

</details>

<details>
<summary><strong>🏭 Novatech Manufacturing Analytics · Data Engineering</strong></summary>

### How do you connect manufacturing data across departments?

I’m developing a portfolio project for a fictional manufacturing company with **10 schemas and 112 tables**. The project brings together PostgreSQL, Python, Pandas, and Power BI.

One modeling question I care about is **what a single row represents**. Joining an order header to five order lines repeats a header-level amount five times. That can quietly inflate a dashboard KPI, even when every join finds a match.

**Focus areas:** relational modeling, synthetic data, foreign-key relationships, validation, and reporting tables.

</details>

<details>
<summary><strong>🎓 Placement Dashboard · Power BI and DAX</strong></summary>

### How do placement outcomes vary by branch and degree?

I built a Power BI dashboard to explore placement rates, company hiring, salary bands, and the highest packages offered. Slicers and drilldowns let readers compare branches and degrees.

**A question to explore:** Does the branch with the highest individual offer also place the largest share of its students? The dashboard lets a reader investigate those as two separate measures.

</details>

<details>
<summary><strong>🧪 Classification Baseline · Data Science in Excel</strong></summary>

### How much can a single feature tell us?

I tested how well the last letter of a name predicted a recorded label in a sample dataset. I used a **stratified 70/30 split**, estimated letter frequencies on the training set, and evaluated the rule on held-out rows.

I compared **accuracy, precision, recall, and F1** to see where the rule made errors. The exercise showed me why a strong overall score can hide weak performance for one class.

</details>

## 🔀 From source records to a dashboard

When a KPI looks unusual, I follow the same path in reverse. I check the reporting table, inspect the transformation, then compare the affected records with the source.

```mermaid
flowchart TD
    A["Source transactions"] --> B["Check keys, types and row grain"]
    B --> C["Reconcile source and export"]
    C --> D{"Do the records agree?"}
    D -->|No| E["Trace missing IDs and amount differences"]
    E --> B
    D -->|Yes| F["Build the reporting table"]
    F --> G["Power BI: compare category margins"]
    F --> H["Python: investigate unusual records"]

    classDef source fill:#132638,stroke:#7DD3FC,color:#E7F5FF
    classDef check fill:#182F33,stroke:#5EEAD4,color:#E6FFFA
    classDef issue fill:#30233C,stroke:#C4B5FD,color:#F5F0FF
    class A,B,F source
    class C,D,G,H check
    class E issue
```

<a id="puzzle"></a>

## 🕵️ SQL puzzle · Would you approve this export?

The export has the expected number of rows. Its grand total matches the source. You have ten seconds to decide whether you would sign off.

| Order | Source | Export |
| --- | ---: | ---: |
| A101 | ₹400 | ₹400 |
| A102 | ₹350 | ₹250 |
| A103 | ₹250 | ₹350 |
| **Total** | **₹1,000** | **₹1,000** |

<details>
<summary><strong>Reveal the discrepancy and the SQL check</strong></summary>

**A102 is short by ₹100 and A103 is over by ₹100.** The errors cancel at the total level. Comparing the amounts by order reveals both.

This PostgreSQL query assumes each table contains one row per order with a non-null order ID. The full outer join also finds orders present on only one side.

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

**What if an order has several lines?** First decide whether the check needs to catch line-level errors or only order-level differences. That decision determines the keys and aggregation to use.

</details>

## 🧰 My toolkit

| Area | Tools | What I use them for |
| --- | --- | --- |
| Data engineering | SQL, PostgreSQL | Reconciliation, window functions, data exports, validation |
| Business intelligence | Power BI, DAX | Measures, filter context, drilldowns, KPI reporting |
| Data preparation | Excel, Power Query | Refreshable transformations, pivots, lookup-based checks |
| Programming | Python, Pandas | Exploring datasets and practicing reusable validation checks |
| Cloud learning | GCP, Azure | Studying ingestion, storage, and scheduled transformations |

<a id="contact"></a>

## 🤝 Connect with me

I’m interested in data engineering and analytics opportunities. If your team works on reliable pipelines, reporting, or data quality, I’d enjoy hearing what you’re building.

<p align="center">
  <a href="https://www.linkedin.com/in/arpit-verma-96510524b/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect_with_Arpit-0A66C2?style=for-the-badge" alt="Connect with Arpit on LinkedIn" />
  </a>
  <a href="mailto:vermaarp2361@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-Email_Arpit-164843?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Arpit" />
  </a>
  <a href="https://github.com/arpitverma90?tab=repositories">
    <img src="https://img.shields.io/badge/GitHub-My_Code-202C39?style=for-the-badge&logo=github&logoColor=white" alt="Explore my GitHub repositories" />
  </a>
</p>

<p align="center">
  <img
    width="100%"
    src="https://capsule-render.vercel.app/api?type=waving&height=90&section=footer&color=0:080E1A,50:15384A,100:117D79"
    alt=""
  />
</p>
