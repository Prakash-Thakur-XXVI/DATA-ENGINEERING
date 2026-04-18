<!-- Profile README — Prakash Thakur -->

<h1 align="center">Hi, I'm Prakash Thakur 👋</h1>

<p align="center">
  <b>Data Engineer · Azure · AWS . Python · iPaaS</b><br/>
  Building enterprise-grade data integration & observability platforms
</p>

<p align="center">
  <a href="https://personal-portfolio-d-z8t2.bolt.host/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=About.me&logoColor=white" />
  </a>
  <a href="mailto:prakash7thakur@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/YOUR_LINKEDIN_ID" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
</p>

---

## 🙋‍♂️ About Me

- 🔧 **Data Engineer at InfoOrigin** — working on large-scale Azure cloud integrations
- ☁️ Led end-to-end workflow modernization for **Swiss Re** — migrating Informatica to Azure
- 📊 Built a **Business Workflow Observability Platform** with centralized logging & real-time alerting
- 🤖 Building **ioagentfarm** for **Vantive** — an AI agent framework for automated UI element extraction & test automation metadata generation, running on **AWS Lambda + PostgreSQL + OpenSearch**
- 🐍 Primarily coding in **Python** — API integrations, Azure Functions, AI agents, data processing pipelines
- 📍 Based in **Pune, Maharashtra, India**
- 📬 Reach me at **prakash7thakur@gmail.com**

---

## 🛠️ Tech Stack

**Cloud & Azure**

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Azure Data Factory](https://img.shields.io/badge/Azure_Data_Factory-0062AD?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Azure Functions](https://img.shields.io/badge/Azure_Functions-0062AD?style=for-the-badge&logo=azure-functions&logoColor=white)
![Azure Logic Apps](https://img.shields.io/badge/Azure_Logic_Apps-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![ADLS Gen2](https://img.shields.io/badge/ADLS_Gen2-0089D6?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azure-devops&logoColor=white)

**Languages & APIs**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![REST API](https://img.shields.io/badge/REST_APIs-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Microsoft Graph API](https://img.shields.io/badge/Microsoft_Graph_API-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Coupa API](https://img.shields.io/badge/Coupa_APIs-E2231A?style=for-the-badge&logo=coupa&logoColor=white)

**Monitoring & Tools**

![Kibana](https://img.shields.io/badge/Kibana-005571?style=for-the-badge&logo=kibana&logoColor=white)
![Application Insights](https://img.shields.io/badge/Application_Insights-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)

**AI & Automation**

![Claude API](https://img.shields.io/badge/Claude_API-D97706?style=for-the-badge&logo=anthropic&logoColor=white)
![LLM Agents](https://img.shields.io/badge/LLM_Agents-7C3AED?style=for-the-badge&logo=openai&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white)

**AWS**

![AWS](https://img.shields.io/badge/Amazon_AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge&logo=aws-lambda&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)

---

## 🚀 Featured Projects

### 🔄 Workflow Integration & Modernization — Swiss Re
> Large-scale migration of enterprise workflows from **Informatica → Microsoft Azure**

- Designed end-to-end data integration architecture: ingestion → processing → storage → monitoring
- Built scalable pipelines using **ADF, Azure Logic Apps, Azure Functions (Python), ADLS Gen2**
- Automated CI/CD across DEV / NON-PROD / PROD using **Azure DevOps**
- **Result: ~50% reduction in data processing time**

---

### 📡 Business Workflow Observability Platform — Azure
> Centralized monitoring & alerting platform for enterprise workflows across Azure environments

- Implemented end-to-end logging, metrics collection & health tracking for workflow failures
- Automated alerts via **Outlook, Microsoft Teams & ServiceNow** on workflow failures
- Built real-time dashboards using **Kibana + KQL + Application Insights**
- **Result: ~60% reduction in Mean Time to Resolution (MTTR)**

---

### 🤖 ioagentfarm — AI Agent Framework for UI Test Automation (Vantive)
> A Python-based multi-agent AI framework built for **Vantive** that parses web application UI and auto-generates structured test automation metadata — backed by AWS cloud infrastructure

- Parses **MHTML files** to extract all UI elements (inputs, buttons, labels, navigation links, read-only fields) from complex Angular web apps
- Uses a **two-role LLM agent pipeline** — Neil (extractor) and Chris (validator/reviewer) — to produce clean, verified JSON output
- Generates precise **XPath and CSS locators** for every element, including Angular two-level sidebar navigation (parent + child `<li>` nodes with zero duplicate locators)
- Handles complex structures: `ibxInfoCard` data rows, read-only labels, Angular router links, and nested component hierarchies
- Outputs structured `ui_elements_metadata` JSON with element name, type, locator strategy, XPath, and description — ready for test automation frameworks
- Backend powered by **AWS Lambda functions** for serverless execution of agent workflows
- Data stored and queried via **PostgreSQL** database for element metadata persistence
- Monitoring and analytics via **AWS OpenSearch dashboards** for agent run visibility and audit trails
- Built with **Python, Claude API (Anthropic), BeautifulSoup, asyncio, AWS Lambda, PostgreSQL, OpenSearch**
- Achieved **55+ elements extracted with zero duplicate locators** across tested pages

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Prakash-Thakur-XXVI&show_icons=true&theme=default&hide_border=true&count_private=true" width="48%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Prakash-Thakur-XXVI&layout=compact&theme=default&hide_border=true" width="40%" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Prakash-Thakur-XXVI&theme=default&hide_border=true" width="60%" />
</p>

---

## 📈 Experience Timeline

| Period | Role | Company |
|--------|------|---------|
| Feb 2024 – Present | Data Engineer | InfoOrigin Pvt. Ltd. |
| Jun 2023 – Jan 2024 | Data Analyst Intern | Accrevent Solution Pvt. Ltd. |
| 2020 – 2023 | BE Engineering | Govt. College of Engineering, Chandrapur |

---

## 🤝 Connect With Me

<p align="center">
  <a href="https://www.linkedin.com/in/[YOUR_LINKEDIN_ID](https://www.linkedin.com/in/prakash-thakur-312458191/)" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  &nbsp;
  <a href="https://personal-portfolio-d-z8t2.bolt.host/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-Visit-000000?style=for-the-badge&logo=About.me&logoColor=white" />
  </a>
  &nbsp;
  <a href="mailto:prakash7thakur@gmail.com">
    <img src="https://img.shields.io/badge/Email-Say_Hi-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Prakash-Thakur-XXVI&label=Profile+Views&color=0078D4&style=flat" />
</p>
