<!-- HEADER BANNER -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:090d16,50:112240,100:0a192f&height=210§ion=header&text=Nguyen%20Dinh%20Bao%20Tan&fontSize=42&fontColor=64ffda&animation=fadeIn&fontAlignY=38&desc=%40SimplyTanas%20%E2%80%A2%20Data%20Science%20%26%20Data%20Warehousing&descAlignY=62&descSize=16&descColor=8892b0" width="100%" />

  <!-- ANIMATED TERMINAL TYPING -->
  <a href="https://github.com/SimplyTanas">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=3000&pause=1000&color=64FFDA¢er=true&vCenter=true&multiline=false&width=650&height=35&lines=Data+Science+Undergraduate+%40+HUIT;Data+Warehousing+%E2%80%A2+ETL+Pipelines+%E2%80%A2+SSIS+%26+SSAS;Machine+Learning+%E2%80%A2+Computer+Vision+%E2%80%A2+Optimization;Self-Hosted+Linux+%26+Docker+Infrastructure" alt="Typing SVG" />
  </a>

  <br/>

  <!-- SOCIAL & ACTION BADGES -->
  <a href="https://www.linkedin.com/in/t%E1%BA%A5n-nguy%E1%BB%85n-%C4%91%C3%ACnh-b%E1%BA%A3o-a929b5323/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/SimplyTanas?tab=repositories">
    <img src="https://img.shields.io/badge/Projects-Explore_Repos-112240?style=for-the-badge&logo=github&logoColor=64ffda" />
  </a>
  <a href="https://github.com/SimplyTanas">
    <img src="https://img.shields.io/github/followers/simplytanas?label=Followers&style=for-the-badge&logo=github&color=090d16&logoColor=64ffda" />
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
