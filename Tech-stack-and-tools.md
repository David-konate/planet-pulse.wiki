# Tech Stack and Tools

"Mandatory" means imposed by the project brief. "Chosen" means decided by the team.

## Application stack

| Layer | Technology | Status | Notes |
|---|---|---|---|
| Web UI | Native JavaScript, hybrid MPA/CSR approach | Mandatory | No front-end framework |
| UI components | Web Components and ES modules | Mandatory | |
| UI libraries | Bootstrap, Bootstrap Icons, Google Fonts (latest versions) | Mandatory | |
| UI language | English | Mandatory | |
| Backend | Java (latest LTS), Spring Boot, Maven (latest stable) | Mandatory | Add any starter required by a feature |
| Database | PostgreSQL 18 | Mandatory | Created and populated with SQL scripts |
| Deployment | Bash scripts run manually on the VPS | Mandatory | The VPS is the staging environment |

Exact versions in use: `TODO (Java, Spring Boot, Maven)`. The Maven versions are recorded in `pom.xml`.

## Tools

| Purpose | Tool | Status | Notes |
|---|---|---|---|
| Source control, issues, board, pull requests, wiki | GitHub | Mandatory | Public repository |
| API testing | Postman | Mandatory | Collections and variables |
| Database design | Looping | Mandatory | MCD and MLD |
| UI design and wireframes | TODO (one shared tool for the whole team) | Mandatory to share | Keeps the UI consistent |
| IDE | TODO | Free | Using the same IDE is recommended |

## Architecture overview

- Browser pages built with Web Components call the backend through a REST API.
- The Spring Boot backend validates input, applies business rules and reads or writes PostgreSQL.
- The backend calls two external services: the REST Countries API (country import) and an AI service (environmental report).
- Exact split between server-rendered pages (MPA) and client-side rendering (CSR): `TODO, see Questions for the PO`.

## Configuration and secrets

- Secrets (database password, AI service key) are never committed.
- They are provided through environment variables or an untracked local file listed in `.gitignore`.
- Document the variable names and their purpose here: `TODO`.

## External services

| Service | Used for | Notes |
|---|---|---|
| REST Countries API | One-time import of countries | |
| AI service | Generating the environmental report | Provider `TODO` |
