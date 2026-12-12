<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:0f172a,100:00a2c6&height=155&section=header&text=Hipolito%20Rodrigues&fontSize=42&fontColor=ffffff&fontAlignY=42&desc=Engenharia%20de%20IA%20%E2%80%A2%20APIs%20em%20Go%20%E2%80%A2%20Python%20%26%20Dados%20%E2%80%A2%20Zoho%20One&descAlignY=68&descSize=16" alt="Banner Hipolito Rodrigues" width="100%" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hipolito-rodrigues-3041bb260/)
[![Email](https://img.shields.io/badge/Email-00A2C6?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hipolitorodrigues@gmail.com)
[![English](https://img.shields.io/badge/English_Version-0F172A?style=for-the-badge)](./README.md)

<br/>

**Developer & Data Analyst em Portugal** — desenvolvo **agentes de IA em infraestrutura privada**, **APIs REST em Go**, **automações e pipelines de BI em Python** e integrações completas no ecossistema **Zoho One**, ligando ERPs, CRMs e operações empresariais em fluxos orientados a dados.

</div>

---

## Principais Áreas de Atuação

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Engenharia de IA &amp; Agentes Privados</h3>
      Desenvolvimento de agentes de IA especializados em infraestrutura privada com <strong>RAG</strong>, <strong>Vector DBs</strong>, <strong>LangChain</strong> e <strong>LangGraph</strong>. Gestão e análise documental e assistentes operacionais com LLMs locais ou em cloud (<strong>Claude</strong>, <strong>Gemini</strong>, <strong>ChatGPT</strong>) e interfaces gráficas personalizadas ou CLI.
    </td>
    <td width="50%" valign="top">
      <h3>Backend em Go &amp; Integrações</h3>
      APIs REST em <strong>Go</strong> ligadas a bases de dados SQL (incluindo integração com o <strong>ERP PHC</strong>), documentação OpenAPI/Swagger, autenticação por API-key e deploy em nuvem — conectando ERPs, CRMs, RH, faturação e sistemas de terceiros.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Automação em Python, Dados &amp; BI</h3>
      Automação operacional, pipelines de ETL, web scraping, modelagem analítica (<strong>Pandas</strong>, <strong>NumPy</strong>) e dashboards executivos em <strong>Power BI (DAX / M)</strong>, <strong>Zoho Analytics</strong> e Python (<strong>Plotly</strong>, <strong>Matplotlib</strong>, <strong>Seaborn</strong>).
    </td>
    <td width="50%" valign="top">
      <h3>Ecossistema Zoho One</h3>
      Customização avançada em <strong>CRM &amp; Books</strong> (Canvas, workflows e rotinas financeiras), ETL completo e BI em <strong>Analytics &amp; Dataprep</strong>, aplicações corporativas em <strong>Creator</strong> e orquestração via <strong>Flow</strong>, <strong>People</strong>, <strong>FSM</strong> e <strong>Deluge</strong>.
    </td>
  </tr>
</table>

---

## Arquitetura Típica de Integração

```mermaid
flowchart LR
    A["ERP PHC & SQL<br/>SQL Server · PostgreSQL · SQLite"] --> B["APIs REST em Go<br/>OpenAPI · Auth API-Key"]
    B --> C["Ecossistema Zoho One<br/>CRM · Books · Creator · Flow"]
    B --> D["Python ETL & BI<br/>Pandas · Power BI · Zoho Analytics"]
    C --> E["Agentes de IA Privados<br/>RAG · LangChain · LangGraph"]
    D --> E

    style A fill:#0f172a,stroke:#00a2c6,color:#ffffff
    style B fill:#007c99,stroke:#0f172a,color:#ffffff
    style C fill:#0f172a,stroke:#00a2c6,color:#ffffff
    style D fill:#0f172a,stroke:#00a2c6,color:#ffffff
    style E fill:#007c99,stroke:#0f172a,color:#ffffff
```

---

## Demos Públicas & Projetos em Evolução

<sub>Grande parte do meu trabalho em produção (integrações ERP, Zoho One e agentes de IA privados) está em repositórios privados. Abaixo estão demos públicas em evolução contínua.</sub>

<table>
  <thead>
    <tr>
      <th align="left" width="28%">Projeto</th>
      <th align="left" width="48%">Descrição</th>
      <th align="left" width="24%">Stack</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <strong><a href="https://github.com/hipolitorodrigues/Golang_d1_API_08">Golang_d1_API_08</a></strong><br/>
        <sub>Backend REST API</sub>
      </td>
      <td valign="top">
        API REST de automóveis desenvolvida em Go com SQLite: operações CRUD em <code>/carros</code>, documentação interativa em <code>/docs</code>, autenticação <code>X-API-Key</code> para endpoints de escrita, <code>POST /reset</code> para restaurar a base de dados a partir de backup e logging estruturado em JSON em <code>logs/api-carros.log</code>.
      </td>
      <td valign="top">
        <code>Go</code> <code>SQLite</code> <code>OpenAPI</code> <code>REST</code> <code>Render</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <strong><a href="https://github.com/hipolitorodrigues/Golang_d1_API_08-UI">Golang_d1_API_08-UI</a></strong><br/>
        <sub>Interface Web Leve</sub>
      </td>
      <td valign="top">
        Interface web rápida e minimalista em <strong>HTML + Tailwind CSS + HTMX</strong> (com o mínimo de vanilla JS) a consumir a API REST em Go alojada no Render.
      </td>
      <td valign="top">
        <code>HTML5</code> <code>Tailwind CSS</code> <code>HTMX</code> <code>JavaScript</code>
      </td>
    </tr>
  </tbody>
</table>

---

## Stack Técnica

| Categoria | Tecnologias |
| :--- | :--- |
| **Linguagens & Web** | ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Deluge](https://img.shields.io/badge/Deluge-2C3E50?style=flat-square) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![HTMX](https://img.shields.io/badge/HTMX-3366CC?style=flat-square&logo=htmx&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![VBA](https://img.shields.io/badge/VBA-217346?style=flat-square) |
| **IA & LLMs** | ![RAG & Vector DBs](https://img.shields.io/badge/RAG_%26_Vector_DBs-007C99?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-2C3E50?style=flat-square) ![OpenAI](https://img.shields.io/badge/OpenAI_ChatGPT-412991?style=flat-square&logo=openai&logoColor=white) ![Claude](https://img.shields.io/badge/Anthropic_Claude-D97706?style=flat-square&logo=anthropic&logoColor=white) ![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) |
| **Zoho One** | ![Zoho CRM](https://img.shields.io/badge/Zoho_CRM-DF242A?style=flat-square&logo=zoho&logoColor=white) ![Zoho Books](https://img.shields.io/badge/Zoho_Books-43A047?style=flat-square&logo=zoho&logoColor=white) ![Zoho Creator](https://img.shields.io/badge/Zoho_Creator-00A2C6?style=flat-square&logo=zoho&logoColor=white) ![Zoho Analytics](https://img.shields.io/badge/Zoho_Analytics-F57C00?style=flat-square&logo=zoho&logoColor=white) ![Zoho Dataprep](https://img.shields.io/badge/Zoho_Dataprep-7B1FA2?style=flat-square&logo=zoho&logoColor=white) ![Zoho Flow](https://img.shields.io/badge/Zoho_Flow-E53935?style=flat-square&logo=zoho&logoColor=white) ![Zoho People](https://img.shields.io/badge/Zoho_People-0288D1?style=flat-square&logo=zoho&logoColor=white) ![Zoho FSM](https://img.shields.io/badge/Zoho_FSM-00897B?style=flat-square&logo=zoho&logoColor=white) |
| **Dados, BDs & BI** | ![SQL Server](https://img.shields.io/badge/SQL_Server-CC292B?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Power BI](https://img.shields.io/badge/Power_BI_%28DAX_%2F_M%29-F2C811?style=flat-square) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) |
| **APIs, Infra & Métodos** | ![REST APIs](https://img.shields.io/badge/REST_APIs-009688?style=flat-square&logo=fastapi&logoColor=white) ![OpenAPI](https://img.shields.io/badge/OpenAPI_%2F_Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=flat-square) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) ![Scrum / Agile](https://img.shields.io/badge/Scrum_%2F_Agile-5C6BC0?style=flat-square) ![BPMN / UML](https://img.shields.io/badge/BPMN_%2F_UML-455A64?style=flat-square) |

---

<div align="center">
  <sub>Disponível para projetos de consultoria, automação, APIs em Go, Engenharia de IA e Zoho One — vamos conversar no <a href="https://www.linkedin.com/in/hipolito-rodrigues-3041bb260/">LinkedIn</a>.</sub>
</div>
