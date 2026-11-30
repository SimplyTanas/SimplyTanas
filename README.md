<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200§ion=header&text=Nguyen%20Dinh%20Bao%20Tan&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Data%20Science%20%7C%20Data%20Engineering%20%7C%20Data%20Warehouse&descAlignY=60&descSize=16" width="100%" />
</div>

<p align="center">
  <a href="https://www.linkedin.com/in/t%E1%BA%A5n-nguy%E1%BB%85n-%C4%91%C3%ACnh-b%E1%BA%A3o-a929b5323/">
    <img src="https://img.shields.io/badge/LinkedIn-Nguyen%20Dinh%20Bao%20Tan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/SimplyTanas">
    <img src="https://img.shields.io/github/followers/simplytanas?label=Follow%20%40SimplyTanas&style=for-the-badge&logo=github&color=181717" />
  </a>
</p>

<img align="right" src="https://media.giphy.com/media/ieyl9zmCjO4b4t6qoY/giphy.gif" width="240" alt="Data Science Gif" />

### 📊 Executive Summary

- 🎓 **Major:** Data Science @ [HCMC University of Industry and Trade (HUIT)](https://huit.edu.vn/)
- 🏗️ **Core Focus:** Data Warehousing, ETL Pipelines, BI Analytics & Applied Data Science.
- 💡 **Data Philosophy:** *"Without data, you're just another person with an opinion."*
- 🤝 **Status:** Open to data projects, research collaborations, and networking!

<br clear="right"/>

---

### 🧬 Metadata & Profile Schema (`profile.py`)

```python
class DataProfile:
    def __init__(self):
        self.name = "Nguyen Dinh Bao Tan"
        self.alias = "SimplyTanas"
        self.pronouns = ["he", "him"]
        self.education = "HCMC University of Industry and Trade (HUIT)"
        self.domain_focus = ["Data Warehouse", "ETL / ELT", "Data Analytics"]
        
        self.tech_stack = {
            "core_languages": ["SQL", "Python", "C", "C++", "C#", "R"],
            "bi_and_etl": ["SSIS", "SSAS", "Power BI"],
            "infrastructure": ["Docker"],
            "exploring_pipeline": ["NoSQL", "Scala", "Julia", "Java", "Ruby", "JavaScript"]
        }

    def connect(self) -> str:
        return "Always happy to talk about data, pipelines, and tech. Say hi! 👋"
