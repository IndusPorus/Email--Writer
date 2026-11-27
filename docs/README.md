# Email Writer Assistant Documentation ✉️🤖

Welcome to the simple developer documentation for the **Email-writer** project!

---

## 📚 Table of Contents

| Number | Document | What is inside? |
| :--- | :--- | :--- |
| **01** | [**Project Overview**](01-overview.md) | What the project does, problems it solves, and high-level workflow. |
| **02** | [**Technology Stack**](02-tech-stack.md) | Simple explanation of all tools: Java, Spring Boot, React, Vite, Chrome Extension, Gemini AI. |
| **03** | [**System Architecture**](03-architecture.md) | How the frontend, backend, and Google AI communicate with simple diagrams. |
| **04** | [**Project Structure**](04-project-structure.md) | Explanation of every folder and important file in the project. |
| **05** | [**How It Works**](05-how-it-works.md) | Step-by-step walkthrough of what happens from button click to generated reply. |
| **06** | [**API Documentation**](06-api-documentation.md) | How the `/api/email/generate` endpoint works, request/response formats, and examples. |
| **07** | [**Database & Data Storage**](07-database.md) | Why there is NO database and how user emails are kept 100% private. |
| **08** | [**Important Code**](08-important-code.md) | Simple line-by-line breakdown of the most important functions in the project. |
| **09** | [**Setup & How to Run**](09-setup.md) | Step-by-step instructions to start the backend, frontend, and Chrome extension. |
| **10** | [**Testing Guide**](10-testing.md) | What tests exist, how to run them, and tests to add later. |
| **11** | [**Problems, Bugs & Solutions**](11-problems-and-solutions.md) | Real code bugs found during inspection and how to fix them. |
| **12** | [**Design Decisions**](12-design-decisions.md) | Why we chose this architecture, backend proxy, and tech stack. |
| **13** | [**Future Improvements**](13-future-improvements.md) | Cool features to add next (streaming text, tone selector in Gmail, caching). |
| **★** | [**API Endpoints Reference**](endpoints.md) | Detailed listing of all internal, external, and client endpoints with request/response schemas and code examples. |

---

## 🚀 Quick Architecture Diagram

```mermaid
graph LR
    React["React Web App<br/>(localhost:5173)"] -->|Sends email text| Backend["Spring Boot Backend<br/>(localhost:8080)"]
    Ext["Gmail Chrome Extension"] -->|Sends email text| Backend
    Backend -->|Calls AI with Secret Key| Gemini["Google Gemini AI"]
    Gemini -->|Returns AI reply| Backend
    Backend -->|Returns reply text| React
    Backend -->|Returns reply text| Ext
```
