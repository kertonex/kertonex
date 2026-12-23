<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080D1A,40:172554,75:3730A3,100:2563EB&height=220&section=header&text=Kertonex&fontSize=58&fontColor=FFFFFF&fontAlignY=38&desc=FULL-STACK-SOFTWARE-ENGINEER&descSize=17&descAlignY=60&animation=fadeIn" width="100%" alt="Kertonex | Thomas Scheiermann | Full-Stack Software Engineer"/>

<h1>Thomas Scheiermann</h1>

<p><strong>Full-Stack Software Engineer</strong></p>

**Backend Engineering · Software Architecture · DevOps & DevSecOps**

<br/>

<a href="https://github.com/kertonex">
  <img src="https://img.shields.io/badge/GitHub-Kertonex-181717?style=for-the-badge&logo=github&logoColor=white" alt="Kertonex GitHub profile"/>
</a>
&nbsp;&nbsp;
<a href="https://hub.xerj.org/contributors/kertonex">
  <img src="https://hub.xerj.org/contributors/kertonex/badge.svg" alt="XERJ Corpus Hub contributor badge"/>
</a>

<br/><br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=2800&pause=900&color=60A5FA&center=true&vCenter=true&width=700&lines=Full-Stack+Software+Engineering;Backend+Architecture+%26+API+Development;Secure+Software+Development;Data+Integrity+%26+Transaction+Reliability;DevOps+%26+DevSecOps" width="100%" alt="Technical focus: full-stack engineering, backend architecture, API development, security, and DevOps"/>

</div>

<p align="center">
  <a href="./README.de.md">🇩🇪 Deutsch</a>
  &nbsp;·&nbsp;
  <strong>🇬🇧 English</strong>
</p>

---

## 👨‍💻 About Me

Hi, I'm **Thomas Scheiermann**, the developer behind **Kertonex**! 👋

I build full-stack applications with React and TypeScript on the frontend and Python on the backend. My work includes technologies such as FastAPI, SQLAlchemy, and PostgreSQL.

I believe an application should do more than work along its intended path. That's why I consider potential failure scenarios early in the planning and architecture process. I think about unexpected inputs, required permissions, and how a system should behave when requests arrive concurrently or operations are interrupted.

I don't rely on automated tests alone to check these scenarios. I also work through important application flows myself and deliberately explore unusual situations. I look for defects and potential weaknesses that may go unnoticed during conventional testing.

This is particularly important in areas such as authentication and transaction processing, where mistakes can have significant financial and security implications. Secure software development is therefore another key focus of my work. I consider security as early as possible, from architecture and authorization concepts through implementation and testing.

I also use Docker, CI/CD pipelines, and DevSecOps practices to support development and delivery.

---

## ⚙️ Featured Project: Idemerax

<div align="center">

<a href="https://github.com/kertonex/Idemerax">
  <img src="https://raw.githubusercontent.com/kertonex/Idemerax/main/frontend/src/assets/idemerax-logo.svg" alt="Idemerax transaction platform logo" width="96"/>
</a>

<h3>Idemerax</h3>

**A full-stack platform for reliable transaction processing.**

<a href="https://github.com/kertonex/Idemerax">
  <img src="https://img.shields.io/badge/Project-Explore%20Idemerax-181717?style=for-the-badge&logo=github&logoColor=white" alt="Explore the Idemerax GitHub repository"/>
</a>

<br/><br/>

<p>
  <a href="https://github.com/kertonex/Idemerax/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/kertonex/Idemerax/ci.yml?branch=main&label=CI%20%C2%B7%20Quality%20%26%20Security&logo=github" alt="Idemerax CI status: quality and security"/>
  </a>
  <img src="https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-2563EB?logo=react&logoColor=white" alt="Idemerax frontend: React and TypeScript"/>
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white" alt="Idemerax backend: FastAPI"/>
  <img src="https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql&logoColor=white" alt="Idemerax database: PostgreSQL"/>
</p>

</div>

**Idemerax** is my full-stack project focused on reliable transaction processing between internal accounts in a simulated financial environment.

A central engineering challenge is ensuring that requests are handled correctly. The system is designed to remain consistent when requests arrive more than once or concurrently, are retried, or are interrupted by network issues.

### Key Engineering Areas

- **Transaction Processing:** Simulated transfers between accounts with consistent transaction states and balance updates.
- **Idempotency:** Idempotency keys and request fingerprinting to prevent duplicate transaction execution.
- **Concurrent Request Protection:** Handling simultaneous requests for the same logical transaction without executing a transfer more than once.
- **Retries & Recovery:** Handling uncertain outcomes and interrupted operations through durable recovery data and transaction status checks.
- **Data Integrity:** Maintaining consistency through database constraints, application-level validation, and explicit transaction boundaries.
- **Automated Testing:** Backend and frontend tests covering functionality, integrations, and API behavior.

### Technology Stack

| Area | Technologies |
|:--|:--|
| ⚛️ **Frontend** | React · TypeScript · Vite · Tailwind CSS |
| 🐍 **Backend** | Python · FastAPI · Pydantic · SQLAlchemy |
| 🗄️ **Database** | PostgreSQL |
| 🔄 **Database Migrations** | Alembic |
| 🔐 **Authentication** | Argon2id · JWT (RS256) |
| 🐳 **Infrastructure** | Docker · Docker Compose |
| 🧪 **Testing** | pytest · Coverage.py · Vitest · React Testing Library |
| ✨ **Code Quality** | Ruff · ESLint · TypeScript · Prettier |
| 🚀 **CI / DevSecOps** | GitHub Actions · Gitleaks · Bandit · Trivy · CodeQL |

<sub>Idemerax is an MVP and an engineering demonstration project. It supports simulated transfers between internal financial accounts. No real money is moved, and it does not integrate with external banks or payment providers.</sub>

---

## 🛠️ Technologies & Tools

An overview of the technologies and tools I use across my projects.

### 🎨 Frontend Development

- HTML5 & CSS3
- TypeScript
- React
- Vite
- Tailwind CSS
- Responsive web development
- Component-based user interfaces
- REST API integration

### ⚙️ Backend & APIs

- Python
- FastAPI
- REST API development
- Pydantic (data validation and models)
- SQLAlchemy (Object-Relational Mapping)

In backend development, I pay particular attention to:

- Clear API architectures
- Well-designed data models
- Separation of application responsibilities
- Data validation and secure data handling
- Maintainable and scalable code

### 🗄️ Databases

- PostgreSQL
- SQLite
- SQL
- Relational database design
- Database migrations with Alembic
- Data integrity and consistency

### 🔐 DevOps & DevSecOps

- Docker & containerization
- Docker Compose
- CI/CD pipelines
- Git & version control
- GitHub Actions
- Automation of development and deployment processes
- Secure software development practices
- Automated security checks with Gitleaks, Bandit, Trivy, and CodeQL

### 🧪 Testing & Code Quality

<div align="left">
<img src="https://img.shields.io/badge/pytest-Testing-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest testing framework"/>
<img src="https://img.shields.io/badge/Vitest-Testing-6E9F18?style=flat-square&logo=vitest" alt="Vitest testing framework"/>
<img src="https://img.shields.io/badge/Ruff-Linting-D7FF64?style=flat-square" alt="Ruff Python linter"/>
<img src="https://img.shields.io/badge/Pre--commit-Quality%20Checks-FAB040?style=flat-square" alt="Pre-commit quality checks"/>
</div>

- Backend unit and integration tests
- Frontend component tests
- React Testing Library
- Exploratory and manual testing
- Test coverage analysis
- Code formatting and linting with Ruff, ESLint, and Prettier
- Automated test execution

---

## 🌍 Open Source Contributions

### XERJ Corpus Hub

My work on **Idemerax was selected for inclusion in the XERJ Corpus Hub**.

**XERJ** is a local neurosymbolic search engine for AI agents. It indexes source code, documentation, specifications, and logs. Through MCP and an Elasticsearch-compatible REST API, AI agents can search for specific information and retrieve relevant results with source references.

The **XERJ Corpus Hub** provides a searchable library of version-pinned software repositories. AI agents can retrieve relevant code sections instead of loading entire repositories into their context. This can reduce token consumption while making it possible to trace results back to specific files and lines of code.

Through my selected contribution, I support the development of this infrastructure and its goal of making real-world software implementations more accessible to AI-assisted software development.

My work is represented in the XERJ ecosystem through two repositories:

**⚙️ Idemerax**

My full-stack transaction processing project, featuring simulated account transfers, idempotency, concurrent request handling, and data integrity. My selected contribution focuses on the frontend implementation of card management.

[![Idemerax Corpus](https://img.shields.io/badge/Idemerax_Corpus-Explore-2563EB?style=for-the-badge&logo=github&logoColor=white)](https://hub.xerj.org/corpus/kertonex--idemerax)

**👤 Kertonex**

My personal GitHub profile repository, which is also included as a separate searchable corpus in the XERJ Corpus Hub. It contains structured information about my technical background, engineering focus, and projects.

[![Kertonex Profile Corpus](https://img.shields.io/badge/Kertonex_Corpus-Explore-2563EB?style=for-the-badge&logo=github&logoColor=white)](https://hub.xerj.org/corpus/kertonex--kertonex)

**🌐 My XERJ Contributor Profile**

[![Contributor Profile](https://img.shields.io/badge/Contributor_Profile-View-181717?style=for-the-badge&logo=github&logoColor=white)](https://hub.xerj.org/contributors/kertonex)

---

## 📫 Contact

If you have questions about my projects, would like to exchange technical ideas, or simply get in touch, feel free to reach out by email.

<div align="center">

<a href="mailto:tscheiermann.dev@gmail.com">
  <img src="https://img.shields.io/badge/Email-Get%20in%20Touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Contact Thomas Scheiermann by email"/>
</a>

<br/>

<a href="mailto:tscheiermann.dev@gmail.com">
  <strong>tscheiermann.dev@gmail.com</strong>
</a>

<br/><br/>

**Thanks for visiting! ⭐**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,50:312E81,100:080D1A&height=110&section=footer" width="100%" alt="Kertonex profile footer graphic"/>

</div>
