<div align="center">

# Hi, I'm Vipul Malyan 👋

**Software Engineer @ LTM · Backend · GenAI · Cloud**

I build secure, multi-tenant backend systems and GenAI features for enterprise products.

<a href="https://vipulmalyan.netlify.app"><img src="https://img.shields.io/badge/Portfolio-vipulmalyan.netlify.app-111827?style=flat-square&logo=netlify&logoColor=white" /></a>
<a href="https://linkedin.com/in/vipulmalyan"><img src="https://img.shields.io/badge/LinkedIn-vipulmalyan-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
<a href="mailto:malyanvipul@gmail.com"><img src="https://img.shields.io/badge/Email-malyanvipul@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" /></a>

</div>

---

## About Me

<img align="right" alt="coding" width="300" src="https://media.giphy.com/media/L8K62iTDkzGX6/giphy.gif"/>

- 🏢 Software Engineer at **LTM**, working on **BlueVerse OPSight**, an enterprise ITSM analytics platform
- 🔐 I work mostly on the backend: **data pipelines, IAM/SSO, app security and CI/CD**
- 🤖 I build GenAI features with **Azure OpenAI** and RAG
- 🚇 After hours I build **Delhi Transit Pulse**, a live map of Delhi's buses
- 🎯 Currently learning: _Kafka · WebSockets · agent orchestration_

<br clear="right"/>

---

## Featured Projects

### 🏢 [BlueVerse OPSight](https://blueverseopsight.ltm.com/)

**Multi-tenant ITSM and APPM analytics platform at LTM, with a GenAI assistant.** It pulls data from ServiceNow, Jira and file uploads.

- ⚡ Built **parallel ServiceNow and Jira ingestion** with idempotent batch upserts, atomic row locks and resumable fetches
- 🔐 Upgraded **Keycloak 18 → 26** and made login **SSO-only** through Microsoft Entra ID (OIDC), with concurrent-session control
- 🛡️ Hardened security with **nonce-based CSP**, security headers, rate limiting and **Azure Key Vault** as the only source of secrets
- 🤖 Moved the GenAI layer (**Azure OpenAI GPT-5**) to keyless Service Principal auth
- 🚀 Built **GitHub Actions CI/CD** for QA and production, with health checks and snapshot rollback

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" /> <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" /> <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" /> <img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white" /> <img src="https://img.shields.io/badge/Azure_OpenAI-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" />

### 🚇 Delhi Transit Pulse · _personal project, in progress_

**Live map of every Delhi bus, built on the city's open GTFS-Realtime feed.**

- 📡 A Spring Boot backend polls the feed every 5 seconds and decodes the protobuf data
- 🗺️ A React map built with Leaflet clusters thousands of buses and tags each one as **active, idle or long stationary**, using a 10 m movement anchor
- 🧯 If a refresh comes back with fewer than 500 buses, it keeps the last good snapshot, so a bad feed can't wipe the map
- 🔑 Sign-in uses Keycloak with Google, and the API is protected by JWTs
- 🛣️ Next up: Redis, Kafka, WebSockets and a RAG trip assistant

<img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" /> <img src="https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=springboot&logoColor=white" /> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" /> <img src="https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white" /> <img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white" /> <img src="https://img.shields.io/badge/🔒_Private_repo-demo_on_request-555?style=flat-square" />

<!-- Upload the screenshot to the profile/ folder, then uncomment:
<img src="./profile/delhi-transit-pulse.png" alt="Delhi Transit Pulse" width="100%" />
-->

### 🏭 [Euro Forge](https://www.euroforge.co.in/) · _client website_

**Website for an ISO 9001 and 45001 certified maker and exporter of automotive hand tools.** It was designed for overseas buyers who scan rather than read.

- 🧰 The catalogue lets buyers browse 39 products across 8 families, and the PDF catalogue is still available to download
- 🏅 Certifications and the founding year sit right under the headline, and the next trade fair is pinned at the top
- 📱 Pages stay light and mobile-first, so they load on a phone in a busy exhibition hall

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" /> <img src="https://img.shields.io/badge/UI%2FUX_Design-FF6B6B?style=flat-square&logo=figma&logoColor=white" />

---

## Tech Stack

**Languages**
<br/><img src="https://skillicons.dev/icons?i=java,python,typescript,javascript&perline=10" />

**Backend · Frontend · Data**
<br/><img src="https://skillicons.dev/icons?i=spring,django,fastapi,vue,react,nextjs,angular,postgres,mysql,mongodb,redis&perline=11" />

**Cloud · DevOps · Tools**
<br/><img src="https://skillicons.dev/icons?i=azure,docker,nginx,githubactions,linux,git,postman,maven,idea,vscode&perline=10" />

**AI & Identity**
<br/>
<img src="https://img.shields.io/badge/Azure_OpenAI-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/RAG-FF6B35?style=flat-square" />
<img src="https://img.shields.io/badge/Vector_DBs-6C63FF?style=flat-square" />
<img src="https://img.shields.io/badge/AI_Agents-7B1FA2?style=flat-square" />
<img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white" />
<img src="https://img.shields.io/badge/OIDC_%2F_SSO-0F172A?style=flat-square&logo=openid&logoColor=white" />

---

## GitHub Activity

<div align="center">
  <img src="./profile/streak.svg" alt="GitHub streak" />
</div>
