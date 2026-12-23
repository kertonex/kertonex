
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080D1A,40:172554,75:3730A3,100:2563EB&height=220&section=header&text=Kertonex&fontSize=58&fontColor=FFFFFF&fontAlignY=38&desc=FULL-STACK-SOFTWAREENTWICKLER&descSize=17&descAlignY=60&animation=fadeIn" width="100%" alt="Kertonex | Thomas Scheiermann | Full-Stack-Softwareentwickler"/>

<h1>Thomas Scheiermann</h1>

<p><strong>Full-Stack-Softwareentwickler</strong></p>

**Backend-Entwicklung · Softwarearchitektur · DevOps & DevSecOps**

<br/>

<a href="https://github.com/kertonex">
  <img src="https://img.shields.io/badge/GitHub-Kertonex-181717?style=for-the-badge&logo=github&logoColor=white" alt="Kertonex GitHub-Profil"/>
</a>
&nbsp;&nbsp;
<a href="https://hub.xerj.org/contributors/kertonex">
  <img src="https://hub.xerj.org/contributors/kertonex/badge.svg" alt="XERJ Corpus Hub Contributor-Badge"/>
</a>

<br/><br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=2800&pause=900&color=60A5FA&center=true&vCenter=true&width=700&lines=Full-Stack-Softwareentwicklung;Backend-Architektur+%26+API-Entwicklung;Sichere+Softwareentwicklung;Datenintegrit%C3%A4t+%26+Transaktionszuverl%C3%A4ssigkeit;DevOps+%26+DevSecOps" width="100%" alt="Technische Schwerpunkte: Full-Stack-Entwicklung, Backend-Architektur, API-Entwicklung, Sicherheit und DevOps"/>

</div>

<p align="center">
  <strong>🇩🇪 Deutsch</strong>
  &nbsp;·&nbsp;
  <a href="./README.md">🇬🇧 English</a>
</p>

---

## 👨‍💻 Über mich

Hallo, ich bin **Thomas Scheiermann**, der Entwickler hinter **Kertonex**! 👋

Ich entwickle Full-Stack-Anwendungen mit React und TypeScript im Frontend sowie Python im Backend. Dabei arbeite ich unter anderem mit FastAPI, SQLAlchemy und PostgreSQL.

Mir ist wichtig, dass eine Anwendung nicht nur im vorgesehenen Ablauf funktioniert. Deshalb denke ich mögliche Fehlerfälle bereits bei der Planung und Architektur mit. Ich überlege, welche unerwarteten Eingaben auftreten können, welche Berechtigungen erforderlich sind und wie sich das System bei parallelen Anfragen oder unterbrochenen Abläufen verhalten soll.

Diese Fälle prüfe ich anschließend nicht nur mit automatisierten Tests. Ich gehe wichtige Abläufe auch selbst durch und probiere bewusst ungewöhnliche Situationen aus. Dabei suche ich gezielt nach Fehlern und möglichen Schwachstellen, die bei gewöhnlichen Testabläufen unentdeckt bleiben können.

Gerade bei Authentifizierung und Transaktionsverarbeitung können Fehler erhebliche finanzielle und sicherheitsrelevante Folgen haben. Ein weiterer Schwerpunkt meiner Arbeit ist deshalb die sichere Softwareentwicklung. Ich berücksichtige Sicherheitsaspekte möglichst früh, angefangen bei der Architektur und den Berechtigungskonzepten bis hin zur Implementierung und zum Testen.

Für die Entwicklung und Bereitstellung nutze ich außerdem Docker, CI/CD-Pipelines und DevSecOps-Praktiken.

---

## ⚙️ Ausgewähltes Projekt: Idemerax

<div align="center">

<a href="https://github.com/kertonex/Idemerax">
  <img src="https://raw.githubusercontent.com/kertonex/Idemerax/main/frontend/src/assets/idemerax-logo.svg" alt="Logo der Idemerax-Transaktionsplattform" width="96"/>
</a>

<h3>Idemerax</h3>

**Eine Full-Stack-Plattform für zuverlässige Transaktionsverarbeitung.**

<a href="https://github.com/kertonex/Idemerax">
  <img src="https://img.shields.io/badge/Projekt-Idemerax%20ansehen-181717?style=for-the-badge&logo=github&logoColor=white" alt="Idemerax GitHub-Repository ansehen"/>
</a>

<br/><br/>

<p>
  <a href="https://github.com/kertonex/Idemerax/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/kertonex/Idemerax/ci.yml?branch=main&label=CI%20%C2%B7%20Qualit%C3%A4t%20%26%20Sicherheit&logo=github" alt="CI-Status von Idemerax: Qualität und Sicherheit"/>
  </a>
  <img src="https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-2563EB?logo=react&logoColor=white" alt="Idemerax Frontend: React und TypeScript"/>
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white" alt="Idemerax Backend: FastAPI"/>
  <img src="https://img.shields.io/badge/Datenbank-PostgreSQL-336791?logo=postgresql&logoColor=white" alt="Idemerax Datenbank: PostgreSQL"/>
</p>

</div>

**Idemerax** ist mein Full-Stack-Projekt für die zuverlässige Verarbeitung von Transaktionen zwischen internen Konten in einer simulierten Finanzumgebung.

Ein wichtiger Schwerpunkt ist die korrekte Verarbeitung von Anfragen. Das System soll auch dann konsistent bleiben, wenn Anfragen mehrfach oder gleichzeitig eingehen, wiederholt werden oder durch Netzwerkprobleme unterbrochen werden.

### Zentrale technische Schwerpunkte

- **Transaktionsverarbeitung:** Simulierte Überweisungen zwischen Konten mit konsistenten Transaktionszuständen und Kontostandsaktualisierungen.
- **Idempotenz:** Einsatz von Idempotency Keys und Request Fingerprinting, um doppelte Transaktionsausführungen zu verhindern.
- **Schutz vor konkurrierenden Anfragen:** Gleichzeitige Verarbeitung derselben logischen Transaktion, ohne Überweisungen mehrfach auszuführen.
- **Wiederholungsversuche & Recovery:** Behandlung ungewisser Ergebnisse und unterbrochener Abläufe mithilfe dauerhafter Recovery-Daten und einer Transaktionsstatusabfrage.
- **Datenintegrität:** Konsistente Daten durch Datenbank-Constraints, Anwendungsvalidierung und explizite Transaktionsgrenzen.
- **Automatisierte Tests:** Backend- und Frontend-Tests zur Überprüfung von Funktionen, Integrationen und API-Verhalten.

### Technologie-Stack

| Bereich | Technologien |
|:--|:--|
| ⚛️ **Frontend** | React · TypeScript · Vite · Tailwind CSS |
| 🐍 **Backend** | Python · FastAPI · Pydantic · SQLAlchemy |
| 🗄️ **Datenbank** | PostgreSQL |
| 🔄 **Datenbankmigrationen** | Alembic |
| 🔐 **Authentifizierung** | Argon2id · JWT (RS256) |
| 🐳 **Infrastruktur** | Docker · Docker Compose |
| 🧪 **Testing** | pytest · Coverage.py · Vitest · React Testing Library |
| ✨ **Codequalität** | Ruff · ESLint · TypeScript · Prettier |
| 🚀 **CI / DevSecOps** | GitHub Actions · Gitleaks · Bandit · Trivy · CodeQL |

<sub>Idemerax ist ein MVP und ein Engineering-Demonstrationsprojekt. Es unterstützt simulierte Überweisungen zwischen internen Finanzkonten. Es wird kein echtes Geld bewegt und es gibt keine Integrationen mit externen Banken oder Zahlungsdienstleistern.</sub>

---

## 🛠️ Technologien & Tools

Hier findest du einen Überblick über die Technologien und Werkzeuge, die ich in meinen Projekten einsetze.

### 🎨 Frontend-Entwicklung

- HTML5 & CSS3
- TypeScript
- React
- Vite
- Tailwind CSS
- Responsive Webentwicklung
- Komponentenbasierte Benutzeroberflächen
- REST-API-Integration

### ⚙️ Backend & APIs

- Python
- FastAPI
- Entwicklung von REST-APIs
- Pydantic (Datenvalidierung & Datenmodelle)
- SQLAlchemy (Object-Relational Mapping)

Bei der Backend-Entwicklung achte ich besonders auf:

- Klare API-Architekturen
- Durchdachte Datenmodelle
- Saubere Trennung von Anwendungsverantwortlichkeiten
- Datenvalidierung und sichere Datenverarbeitung
- Wartbaren und skalierbaren Code

### 🗄️ Datenbanken

- PostgreSQL
- SQLite
- SQL
- Relationales Datenbankdesign
- Datenbankmigrationen mit Alembic
- Datenintegrität und Datenkonsistenz

### 🔐 DevOps & DevSecOps

- Docker & Containerisierung
- Docker Compose
- CI/CD-Pipelines
- Git & Versionsverwaltung
- GitHub Actions
- Automatisierung von Entwicklungs- und Deployment-Prozessen
- Sichere Softwareentwicklungspraktiken
- Automatisierte Sicherheitsprüfungen mit Gitleaks, Bandit, Trivy und CodeQL

### 🧪 Testing & Codequalität

<div align="left">
<img src="https://img.shields.io/badge/pytest-Testing-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest Testing-Framework"/>
<img src="https://img.shields.io/badge/Vitest-Testing-6E9F18?style=flat-square&logo=vitest" alt="Vitest Testing-Framework"/>
<img src="https://img.shields.io/badge/Ruff-Linting-D7FF64?style=flat-square" alt="Ruff Python-Linter"/>
<img src="https://img.shields.io/badge/Pre--commit-Qualit%C3%A4tspr%C3%BCfungen-FAB040?style=flat-square" alt="Pre-commit Qualitätsprüfungen"/>
</div>

- Backend-Unit- und Integrationstests
- Frontend-Komponententests
- React Testing Library
- Exploratives und manuelles Testen
- Analyse der Testabdeckung
- Codeformatierung und Linting mit Ruff, ESLint und Prettier
- Automatisierte Testausführung

---

## 🌍 Open-Source-Beiträge

### XERJ Corpus Hub

Meine Arbeit an **Idemerax wurde für die Aufnahme in den XERJ Corpus Hub ausgewählt**.

**XERJ** ist eine lokale, neurosymbolische Suchmaschine für KI-Agenten. Sie indexiert Quellcode, Dokumentation, Spezifikationen und Logs. Über MCP und eine Elasticsearch-kompatible REST-API können KI-Agenten gezielt nach Informationen suchen und relevante Ergebnisse mit Quellenangaben abrufen.

Der **XERJ Corpus Hub** stellt eine Bibliothek durchsuchbarer, versionsgebundener Software-Repositories bereit. KI-Agenten können daraus passende Quellcodeabschnitte abrufen, statt ganze Repositories in ihren Kontext zu laden. Das kann den Tokenverbrauch reduzieren. Gleichzeitig lässt sich die Herkunft der Ergebnisse bis zu konkreten Dateien und Codezeilen zurückverfolgen.

Mit meinem ausgewählten Beitrag unterstütze ich die Entwicklung dieser Infrastruktur und das Ziel, reale Softwareimplementierungen für KI-gestützte Softwareentwicklung besser zugänglich zu machen.

Meine Arbeit ist im XERJ-Ökosystem durch zwei Repositories vertreten:

**⚙️ Idemerax**

Mein Full-Stack-Projekt zur Transaktionsverarbeitung mit simulierten Kontoüberweisungen, Idempotenz, gleichzeitigen Anfragen und Datenintegrität. Mein ausgewählter Beitrag betrifft die Frontend-Implementierung der Kartenverwaltung.

[![Idemerax Corpus](https://img.shields.io/badge/Idemerax_Corpus-Ansehen-2563EB?style=for-the-badge&logo=github&logoColor=white)](https://hub.xerj.org/corpus/kertonex--idemerax)

**👤 Kertonex**

Mein persönliches GitHub-Profil-Repository, das zusätzlich als eigenständiges, durchsuchbares Corpus im XERJ Corpus Hub aufgenommen wurde. Es enthält strukturierte Informationen zu meinem technischen Hintergrund, meinen Schwerpunkten und meinen Projekten.

[![Kertonex Profile Corpus](https://img.shields.io/badge/Kertonex_Corpus-Ansehen-2563EB?style=for-the-badge&logo=github&logoColor=white)](https://hub.xerj.org/corpus/kertonex--kertonex)

**🌐 Mein XERJ-Contributor-Profil**

[![Contributor-Profil](https://img.shields.io/badge/Contributor_Profil-Ansehen-181717?style=for-the-badge&logo=github&logoColor=white)](https://hub.xerj.org/contributors/kertonex)

---

## 📫 Kontakt

Wenn du Fragen zu meinen Projekten hast, dich fachlich austauschen oder einfach Kontakt aufnehmen möchtest, freue ich mich über deine Nachricht per E-Mail.

<div align="center">

<a href="mailto:tscheiermann.dev@gmail.com">
  <img src="https://img.shields.io/badge/E--Mail-Kontakt-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Thomas Scheiermann per E-Mail kontaktieren"/>
</a>

<br/>

<a href="mailto:tscheiermann.dev@gmail.com">
  <strong>tscheiermann.dev@gmail.com</strong>
</a>

<br/><br/>

**Vielen Dank für deinen Besuch! ⭐**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,50:312E81,100:080D1A&height=110&section=footer" width="100%" alt="Kertonex Profil-Abschlussgrafik"/>

</div>