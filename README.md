<!-- HEADER BANNER -->
<div align="center">
  <img src="./banner.svg" width="100%" alt="Nguyen Dinh Bao Tan - Data Science & Data Warehousing" />

  <br/><br/>

  <!-- SOCIAL & NAVIGATION BADGES -->
  <a href="https://www.linkedin.com/in/t%E1%BA%A5n-nguy%E1%BB%85n-%C4%91%C3%ACnh-b%E1%BA%A3o-a929b5323/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/SimplyTanas?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-Explore_Code-112240?style=for-the-badge&logo=github&logoColor=64ffda" alt="Repositories" />
  </a>
  <a href="https://github.com/SimplyTanas">
    <img src="https://img.shields.io/github/followers/simplytanas?label=Followers&style=for-the-badge&logo=github&color=090d16&logoColor=64ffda" alt="Followers" />
  </a>
</div>

---

### 💻 Querying Profile Metadata (`SQL Server CLI`)

```sql
SELECT 
    full_name,
    alias,
    affiliation,
    primary_domain,
    status
FROM tanas_dw.dbo.Engineers
WHERE alias = 'SimplyTanas';
```

```text
+----------------------+-------------+-----------------------------------------------+---------------------------------------+------------------------------+
| full_name            | alias       | affiliation                                   | primary_domain                        | status                       |
+----------------------+-------------+-----------------------------------------------+---------------------------------------+------------------------------+
| Nguyen Dinh Bao Tan  | SimplyTanas | HCMC University of Industry and Trade (HUIT)  | Data Warehouse • ETL • Data Science   | Open to Collab & Networking  |
+----------------------+-------------+-----------------------------------------------+---------------------------------------+------------------------------+
1 row affected (0.002 sec)
```

---

### 🔄 End-to-End Data Architecture

```mermaid
flowchart LR
    A[("Raw Data Sources<br/>Python • C++ • APIs")] --> B["ETL & Orchestration<br/>SSIS • Docker • Linux"]
    B --> C[("Data Warehouse & OLAP<br/>SQL Server • SSAS")]
    C --> D["BI & Applied AI<br/>Power BI • ML • CV"]

    style A fill:#0a192f,stroke:#64ffda,stroke-width:2px,color:#ccd6f6
    style B fill:#112240,stroke:#64ffda,stroke-width:2px,color:#ccd6f6
    style C fill:#0a192f,stroke:#64ffda,stroke-width:2px,color:#ccd6f6
    style D fill:#112240,stroke:#64ffda,stroke-width:2px,color:#ccd6f6
```

---

### ⚡ Technical Matrix & Core Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=py,c,cpp,cs,r,docker,linux,git,vscode&theme=dark" alt="Core Languages and Tools" />
  <br/><br/>
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/SSIS_&_SSAS-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="SSIS and SSAS" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=power-bi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/Data_Warehouse-112240?style=for-the-badge&logo=databricks&logoColor=64ffda" alt="Data Warehouse" />
</div>

<br/>

<table>
  <tr>
    <th width="50%">🏗️ Data Engineering, BI & Infra</th>
    <th width="50%">🧠 Languages & Quantitative Computing</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li><b>SQL / T-SQL:</b> <code>██████████</code> <b>100%</b> — Query Optimization & Dimensional Modeling</li>
        <li><b>SSIS & SSAS:</b> <code>██████████</code> <b>100%</b> — ETL Pipelines & Multidimensional OLAP Cubes</li>
        <li><b>Docker & Linux:</b> <code>██████░░░░</code> <b>60%</b> — Containerization & Self-Hosted Infrastructure</li>
        <li><b>Power BI & NoSQL:</b> <code>████░░░░░░</code> <b>40%</b> — <i>In Active Pipeline...</i></li>
      </ul>
    </td>
    <td>
      <ul>
        <li><b>C:</b> <code>██████████</code> <b>100%</b> — Low-Level Systems & Memory Foundations</li>
        <li><b>Python:</b> <code>████████░░</code> <b>80%</b> — Data Analysis, Machine Learning & OpenCV</li>
        <li><b>C++ / C#:</b> <code>████████░░</code> <b>80%</b> — Data Structures, Algorithms & OOP</li>
        <li><b>R / Scala / Julia:</b> <code>██████░░░░</code> <b>60%</b> — Statistical Modeling & Scientific Compute</li>
      </ul>
    </td>
  </tr>
</table>

---

### 🎯 Core Focus & Engineering Domains

| Domain | Key Technologies | Highlights |
| :--- | :--- | :--- |
| **Data Warehousing & BI** | `SQL Server` `SSIS` `SSAS` `Power BI` | Star/Snowflake schema design, automated ETL workflows, and OLAP analytics. |
| **Data Science & ML** | `Python` `Pandas` `Scikit-Learn` `R` | Customer segmentation, time-series forecasting (ARIMA), and predictive modeling. |
| **Computer Vision & Optimization** | `OpenCV` `Python` `C++` | Image processing pipelines and meta-heuristic scheduling algorithms. |
| **Self-Hosted Infrastructure** | `Linux` `Docker` `Git` | Containerized service deployment, reverse proxy routing, and home lab automation. |

---

<div align="center">
  <p>
    <i>"In God we trust. All others must bring data."</i> — W. Edwards Deming
    <br/><br/>
    <b>Always open to discussing Data Architecture, Data Science, or collaborating on interesting projects. Feel free to reach out! 👋</b>
  </p>
</div>
