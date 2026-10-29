# Tech Stack and Tools

**Required** means the project brief imposes it. **Chosen** means the team decided.

## Prerequisites

| langage/software | Version | Where to get it |
|----------|---------|-----------------|
 | Java | 25 | [here](https://www.oracle.com/java/technologies/downloads/#java25) |
 | Intellij | 2026.1.4 | [here](https://www.jetbrains.com/idea/download/?section=windows) | 
 | PostgreSQL | 18 | [here](https://www.postgresql.org/download/) |
 | Studio visual code | 1.140 | [here](https://code.visualstudio.com/download) |
 | Postman | 12.31.2 | [here](https://www.postman.com/downloads/) |
 | Looping | 4.1 | [here](https://www.looping.net/) |

## Stack

| Part | Technology | Type |
|---|---|---|
| Web UI | Native JavaScript, Web Components, ES modules | Required |
| UI style | Bootstrap, Bootstrap Icons, Google Fonts (latest) | Required |
| UI language | English | Required |
| Backend | Java (latest LTS), Spring Boot, Maven (latest stable) | Required |
| Database | PostgreSQL 18, set up with SQL scripts | Required |
| Deployment | Bash scripts, run by hand on the VPS (staging) | Required |

## Tools

| Use | Tool | Type |
|---|---|---|
| Code, issues, board, pull requests, wiki | GitHub | Required |
| API tests | Postman | Required |
| Database design | Looping | Required |
| UI design | Excalidraw | Required |
| IDE | VSC and Intellij | Chosen |

## How it fits together

- The browser pages call the backend through a REST API.
- The backend checks the data, applies the rules and talks to PostgreSQL.
- It also calls two outside services: REST Countries (import) and an AI service (report).
