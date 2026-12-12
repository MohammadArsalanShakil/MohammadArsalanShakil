<!-- Header Banner (switches with the viewer's GitHub theme) -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png" />
    <img alt="arsalan.shakil — Mohammad Arsalan Shakil, Senior .NET Engineer · AI (RAG, MCP, LLM integration)" src="assets/banner-dark.png" width="100%" />
  </picture>
</p>

<h3 align="center">Senior .NET Engineer · AI (RAG, MCP, LLM integration)</h3>

<p align="center">
  <img alt="ASP.NET Core and Azure in production · RAG, MCP servers and LLM integration · Keycloak, OAuth 2.0 and OpenID Connect · 4+ years shipping .NET and React" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1200&color=38BDF8&center=true&vCenter=true&width=700&lines=ASP.NET+Core+%26+Azure+in+production;RAG+%C2%B7+MCP+servers+%C2%B7+LLM+integration;Keycloak+%C2%B7+OAuth+2.0+%C2%B7+OpenID+Connect;4%2B+years+shipping+.NET+%26+React" />
</p>

<p align="center">
  <a href="https://arsalan-shakil.vercel.app/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-arsalan--shakil.vercel.app-235C46?style=for-the-badge" /></a>
  &nbsp;
  <a href="https://arsalan-shakil.vercel.app/cv.html"><img alt="View CV" src="https://img.shields.io/badge/CV-View-182D27?style=for-the-badge" /></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/marsalanshakil"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  &nbsp;
  <a href="mailto:arsalanshakil9@gmail.com"><img alt="Email arsalanshakil9@gmail.com" src="https://img.shields.io/badge/Email-Get%20in%20Touch-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---

## About me

I'm a senior .NET engineer in Lahore, Pakistan, and I build AI features that hold up in production. I care about retrieval that is actually correct (SQL for exact answers, vectors only where they earn their place) and about AI tools that keep data private and show their working.

- **.NET in production:** 4+ years of ASP.NET Core, Blazor and React applications for financial-services, healthcare and aerospace research teams, deployed on Azure
- **Identity and integrations:** Keycloak, OAuth 2.0 and OpenID Connect single sign-on, multi-tenant sign-in, user migrations, Xero and webhook integrations with n8n
- **AI and LLMs:** RAG pipelines, MCP servers, provider-agnostic LLM back ends, local models with Ollama, structured extraction
- **Education:** MS in Data Science (Cum Laude), thesis on GAN training stability; BS in Computer Science, both from Bahria University
- **Background:** real-time distributed systems on the actor model, plus Arduino, Raspberry Pi and NodeMCU projects

Open to senior .NET / AI roles and to freelance projects: [portfolio](https://arsalan-shakil.vercel.app/) · [CV](https://arsalan-shakil.vercel.app/cv.html)

---

## Live apps

| App | What it does | Stack |
|---|---|---|
| [**Resource Manager**](https://resource-manager-sepia.vercel.app/) | Public catalogue of AI tools, models, agent skills, news and service status; compares models on context window and price per million tokens | `Next.js` `Supabase` `Vercel` |
| [**Algorithm Visualizer**](https://algorithm-visualizer-seven-iota.vercel.app/) | Step-by-step dry runs and diagrams for 456 algorithms across 13 categories, each tracer tested against a reference version | `Next.js` `React` `TypeScript` |
| [**Quran Study**](https://quran-study-sigma.vercel.app/) | Read and study the Quran with translations, tafsir, word-by-word and audio; reading needs no account | `Next.js` `Supabase` |
| [**Ledgerly AI**](https://ledgerly-ai-pink.vercel.app/) *(early preview)* | Multi-currency personal finance assistant with an ML categoriser and LLM insights | `Next.js` `Supabase` `ML` |
| [**Cactus Voice POC**](https://cactus-voice-poc.vercel.app/) | Speech to text to tool calls with two small models running in the browser, against a pretend smart home | `Vite` `React` `TypeScript` |

## Featured AI and .NET projects

| Project | What it does | Stack |
|---|---|---|
| [**groq-chat**](https://github.com/MohammadArsalanShakil/groq-chat) | React chat app with a .NET back end on Groq; a history toggle shows how LLMs depend on the context they are given; keys stay server-side, token usage shown | `C#` `.NET` `React` `Groq` |
| [**DevKnowledgeAI**](https://github.com/MohammadArsalanShakil/DevKnowledgeAI) | Local CLI for questions across PDF books, with source quotes and page citations; declines answers it can't verify | `Python` `LangChain` `Ollama` |
| [**PSX**](https://github.com/MohammadArsalanShakil/PSX) | Daily Pakistan Stock Exchange briefing from KSE-100 data and LLM-filtered news, plus an on-demand agent that reviews listed companies against audited financials; provider-agnostic LLM back end, retries, failure alerts, 30 offline tests | `Python` `LLM` |
| [**EdgeHarness**](https://github.com/MohammadArsalanShakil/EdgeHarness) | Early-stage agent harness for local LLMs on a Raspberry Pi, with schema-checked tool calls and a permission layer for hardware actions | `Python` `llama.cpp` `MQTT` |
| **Medical image de-identification** *(private)* | Local .NET tool that removes patient details from DICOM, PNG and JPEG images, plus an MCP server so an AI assistant can run it without seeing the data; 119 tests | `.NET 10` `MCP` `Tesseract` |
| **BankRAG** *(private)* | Local MCP server for questions about bank statements: SQL for exact aggregation, vector search for free text; no data leaves the machine | `Python` `SQLite` `sqlite-vec` `MCP` |

## Other projects

| Project | What it does | Stack |
|---|---|---|
| [**DbCopy**](https://github.com/MohammadArsalanShakil/Database-Transfer) | Copies a SQL Server database's schema and data to another instance, using SMO to resolve dependencies | `C#` `.NET` `SQL Server` |
| [**DbDriftChecker**](https://github.com/MohammadArsalanShakil/DbDriftChecker-oss) | Reports schema and data drift between two SQL Server databases | `C#` `.NET 8` |
| [**JwtAuthRefreshTokenAPI**](https://github.com/MohammadArsalanShakil/JwtAuthRefreshTokenAPI) | JWT authentication with a refresh-token flow for an ASP.NET Core API | `C#` `.NET` |
| [**CryptographyUtils**](https://github.com/MohammadArsalanShakil/Messenger) | Cryptography helpers published on NuGet as `CryptographyUtils` for .NET applications | `C#` `.NET` `NuGet` |
| [**WeatherApp**](https://github.com/MohammadArsalanShakil/WeatherApp) | Current-weather app in Blazor using OpenWeatherAPI | `Blazor` `C#` |
| [**Solar_Electricity_Calc**](https://github.com/MohammadArsalanShakil/Solar_Electricity_Calc) | Residential solar and battery sizing calculator, checked against a worked example with golden-master tests | `FastAPI` `React` `Python` |
| [**Nexus_System_Monitor**](https://github.com/MohammadArsalanShakil/Nexus_System_Monitor) | Browser HUD dashboard for live CPU, GPU, memory, network and temperature readings | `Python` `HTML` |
| [**Local LLMs on Android**](https://github.com/MohammadArsalanShakil/Running-Ollama-StableLM-1.6B-on-Android) | Guide to running Ollama and StableLM 2 1.6B fully on an Android phone | `Ollama` `Termux` |

---

## Tech stack

**.NET and back end:** C#, ASP.NET Core, .NET MVC, Blazor, Entity Framework, REST APIs, SignalR, FastAPI

**AI and data:** RAG, MCP servers, LLM integration, Ollama and local models, pgvector, sqlite-vec, sentence-transformers, LangChain, Pandas, scikit-learn

**Identity:** Keycloak, OAuth 2.0, OpenID Connect, OpenIddict, ASP.NET Identity, JWT

**Front end and mobile:** React, React Native, Angular, Next.js, TypeScript, Flutter

**Cloud and DevOps:** Azure, Azure DevOps, GitHub Actions, Docker, IIS, n8n, Vercel

**Databases:** SQL Server, PostgreSQL, SQLite, MySQL, MongoDB, Supabase

**Hardware:** Arduino, Raspberry Pi, NodeMCU / ESP

---

## GitHub stats

<p align="center">
  <img alt="GitHub stats for MohammadArsalanShakil" src="https://github-readme-stats.vercel.app/api?username=MohammadArsalanShakil&show_icons=true&theme=tokyonight&hide_border=true&border_radius=20&include_all_commits=true" height="160" />
  <img alt="Most used languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=MohammadArsalanShakil&layout=compact&theme=tokyonight&hide_border=true&border_radius=20&langs_count=8&hide=makefile" height="160" />
</p>

<p align="center">
  <img alt="GitHub contribution streak" src="https://streak-stats.demolab.com?user=MohammadArsalanShakil&theme=tokyonight&hide_border=true&border_radius=20" height="160" />
</p>

### Work account: [@dejaroworkpk-creator](https://github.com/dejaroworkpk-creator)

<p align="center">
  <a href="https://github.com/dejaroworkpk-creator"><img alt="GitHub stats for dejaroworkpk-creator" src="https://github-readme-stats.vercel.app/api?username=dejaroworkpk-creator&show_icons=true&theme=tokyonight&hide_border=true&border_radius=20" height="160" /></a>
  <a href="https://github.com/dejaroworkpk-creator"><img alt="GitHub contribution streak for dejaroworkpk-creator" src="https://streak-stats.demolab.com?user=dejaroworkpk-creator&theme=tokyonight&hide_border=true&border_radius=20" height="160" /></a>
</p>

---

## Open to work on

**AI features in .NET products** · **RAG and retrieval design** · **MCP servers and agents** · **Keycloak / OpenID Connect sign-in** · **n8n and API integrations**
