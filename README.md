# ✉️ AI Email Writer Assistant 🤖

[![Java](https://img.shields.io/badge/Java-25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0.3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19.2-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7.3-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Material UI](https://img.shields.io/badge/Material_UI-7.3-007FFF?style=for-the-badge&logo=mui&logoColor=white)](https://mui.com/)
[![Chrome Extension](https://img.shields.io/badge/Chrome_Extension-Manifest_V3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://developer.chrome.com/docs/extensions/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-1.5_Flash-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://aistudio.google.com/)

An intelligent, full-stack AI email reply generator that drafts polite, context-aware, and tone-customized email responses in seconds.

The project includes a **Spring Boot REST API backend**, a **standalone React 19 web application**, and a **Google Chrome Browser Extension (Manifest V3)** that integrates directly into the Gmail compose window.

---

## 📌 Table of Contents

- [🌟 Features](#-features)
- [🏗️ System Architecture](#️-system-architecture)
- [📂 Project Structure](#-project-structure)
- [⚙️ Prerequisites](#️-prerequisites)
- [🚀 Quick Start Guide](#-quick-start-guide)
  - [1. Configure API Keys](#1-configure-api-keys)
  - [2. Start the Backend API](#2-start-the-backend-api)
  - [3. Start the React Web Client](#3-start-the-react-web-client)
  - [4. Install the Chrome Extension](#4-install-the-chrome-extension)
- [📡 API Documentation](#-api-documentation)
- [🔒 Privacy & Security](#-privacy--security)
- [🛠️ Tech Stack Overview](#️-tech-stack-overview)
- [📚 Full Documentation Index](#-full-documentation-index)
- [📤 How to Push Changes to GitHub](#-how-to-push-changes-to-github)
- [📄 License](#-license)

---

## 🌟 Features

* **Direct Gmail Integration:** Injects a native-styled **"AI Reply"** button directly into Gmail's compose toolbar next to the Send button.
* **Automatic Context Scraping:** Reads and extracts the text of the incoming email thread automatically without manual copy-pasting.
* **Tone Customization:** Supports configurable reply tones (*Professional*, *Casual*, *Friendly*).
* **Subject Line Suppression:** Instructs the LLM to omit subject lines and formatting fluff so the generated text is immediately ready to send.
* **Standalone Web Dashboard:** A responsive Material UI interface for drafting replies outside of Gmail with one-click clipboard copying.
* **Secure API Gateway:** Keeps your Google Gemini API key protected on the Spring Boot server; never exposed to browser clients.
* **100% Stateless & Private:** No databases or disk logs; user email contents are never stored or tracked.

---

## 🏗️ System Architecture

```mermaid
graph TD
    subgraph Clients["Client Layer"]
        ReactApp["React Web App (Port 5173)<br/>Vite + Material UI + Axios"]
        ChromeExt["Chrome Extension (Manifest V3)<br/>Gmail Content Script (content.js)"]
    end

    subgraph BackendGateway["Spring Boot Backend API (Port 8080)"]
        Controller["EmailGeneratorController<br/>POST /api/email/generate"]
        DTO["EmailRequest DTO<br/>{ emailContent, tone }"]
        Service["EmailGeneratorService<br/>- buildPrompt()<br/>- WebClient POST"]
    end

    subgraph ExternalAI["External AI Service"]
        GeminiAPI["Google Gemini 1.5 Flash<br/>generativelanguage.googleapis.com"]
    end

    ReactApp -- "HTTP POST JSON" --> Controller
    ChromeExt -- "HTTP POST JSON (Fetch)" --> Controller
    Controller --> Service
    Service -- "HTTPS POST (Prompt + Secret Key)" --> GeminiAPI
    GeminiAPI -- "JSON Candidates" --> Service
    Service --> Controller
    Controller -- "Plain Text Reply" --> ReactApp
    Controller -- "Plain Text Reply" --> ChromeExt
```

---

## 📂 Project Structure

```text
Email-writer/
├── email-writer/              # Backend: Spring Boot 4 REST API
│   ├── src/main/java/com/email/writer/
│   │   ├── EmailWriterApplication.java      # Spring Boot application entrypoint
│   │   └── app/
│   │       ├── EmailGeneratorController.java# REST API endpoint (/api/email/generate)
│   │       ├── EmailGeneratorService.java   # Prompt construction & Gemini WebClient
│   │       ├── EmailRequest.java            # DTO model (emailContent, tone)
│   │       └── WebClientConfig.java         # WebClient.Builder Spring bean
│   ├── src/main/resources/
│   │   └── application.properties          # Maps GEMINI_URL and GEMINI_KEY
│   ├── pom.xml                              # Maven configuration & dependencies
│   └── mvnw / mvnw.cmd                      # Maven wrapper scripts
│
├── email-writer-react/        # Frontend: React 19 + Vite + Material UI Web App
│   ├── src/
│   │   ├── App.jsx                          # Main form UI, state, Axios POST call
│   │   └── main.jsx                         # React root mount
│   ├── package.json                         # Node dependencies & build scripts
│   └── vite.config.js                       # Vite configuration
│
├── email-writer ext/          # Chrome Extension: Manifest V3 Content Script
│   ├── manifest.json                        # Extension metadata, permissions & match patterns
│   ├── content.js                           # DOM observer, button injector & Gmail scraper
│   └── content.css                          # Custom extension styles
│
├── docs/                      # Comprehensive developer documentation
│   ├── 01-overview.md                       # Project overview & problem statement
│   ├── 02-tech-stack.md                     # Deep dive into technology choices
│   ├── 03-architecture.md                   # Full architectural specifications
│   ├── 06-api-documentation.md              # REST API details
│   ├── endpoints.md                         # Complete endpoint reference guide
│   └── ...                                  # Additional guides
│
└── README.md                  # Project entry point (this file)
```

---

## ⚙️ Prerequisites

Make sure the following are installed on your machine before running:

1. **Java Development Kit (JDK):** JDK 21+ or JDK 25.
   ```bash
   java -version
   ```
2. **Node.js & npm:** Node.js v18.x or v20+ LTS.
   ```bash
   node -v
   npm -v
   ```
3. **Google Chrome Browser:** For running the Gmail browser extension.
4. **Google Gemini API Key:** A free API key from [Google AI Studio](https://aistudio.google.com/).

---

## 🚀 Quick Start Guide

### 1. Configure API Keys
Set your Gemini API credentials as environment variables in your terminal:

#### Windows PowerShell:
```powershell
$env:GEMINI_URL="https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key="
$env:GEMINI_KEY="your_actual_gemini_api_key_here"
```

#### Windows Command Prompt (CMD):
```cmd
set GEMINI_URL=https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=
set GEMINI_KEY=your_actual_gemini_api_key_here
```

#### macOS / Linux (Bash or Zsh):
```bash
export GEMINI_URL="https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key="
export GEMINI_KEY="your_actual_gemini_api_key_here"
```

---

### 2. Start the Backend API

Navigate to the `email-writer` directory and run the Spring Boot server:

```bash
cd email-writer

# On Windows:
.\mvnw.cmd spring-boot:run

# On macOS / Linux:
./mvnw spring-boot:run
```

* Backend server will start on: **`http://localhost:8080`**

---

### 3. Start the React Web Client

Open a **new terminal tab** and navigate to `email-writer-react`:

```bash
cd email-writer-react
npm install
npm run dev
```

* Web Application will start on: **`http://localhost:5173`**
* Open your browser at `http://localhost:5173` to test the standalone generator.

---

### 4. Install the Chrome Extension

1. Open Google Chrome and go to `chrome://extensions/`.
2. Turn on **Developer mode** (toggle in the top-right corner).
3. Click the **"Load unpacked"** button in the top-left corner.
4. Select the directory:
   ```text
   email-writer ext
   ```
5. Navigate to [Gmail](https://mail.google.com/), open any email, and click **Reply**.
6. You will see a new **"AI Reply"** button in your compose toolbar!

---

## 📡 API Documentation

The backend exposes a single REST endpoint:

### `POST /api/email/generate`

#### Request Headers:
```http
Content-Type: application/json
```

#### Request Body (`EmailRequest`):
```json
{
  "emailContent": "Hi Alex,\nCan we reschedule our project sync to tomorrow at 2 PM?\nThanks,\nSarah",
  "tone": "Professional"
}
```

#### Response (`200 OK`):
```text
Hi Sarah,

Thank you for reaching out. Yes, tomorrow at 2 PM works perfectly for our project sync. Looking forward to speaking then.

Best regards,
Alex
```

#### Test with cURL:
```bash
curl -X POST http://localhost:8080/api/email/generate \
  -H "Content-Type: application/json" \
  -d "{\"emailContent\": \"Can we meet tomorrow at 10 AM?\", \"tone\": \"Professional\"}"
```

For more detailed API specifications, see [`docs/endpoints.md`](docs/endpoints.md) or [`docs/06-api-documentation.md`](docs/06-api-documentation.md).

---

## 🔒 Privacy & Security

* **No Secret Leaks:** The Google Gemini API key is securely stored on the backend server and never sent to clients or browser extensions.
* **Zero Storage (Stateless):** The application does not connect to any database. Email contents are processed in volatile JVM memory and immediately garbage collected.
* **No Telemetry or Logging of Email Body:** Email messages are strictly forwarded to the generative model and discarded.

---

## 🛠️ Tech Stack Overview

| Area | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend Runtime** | Java 25 | High-performance enterprise runtime |
| **Backend Framework** | Spring Boot 4.0.3 | Web server, dependency injection, and REST API |
| **HTTP Client (Backend)** | Spring WebFlux `WebClient` | Non-blocking HTTP client for communicating with Gemini |
| **Utility / Models** | Project Lombok | Auto-generates getters, setters, constructors |
| **JSON Parser** | Jackson (`ObjectMapper`) | Navigates Gemini candidate response JSON tree |
| **Frontend Framework** | React 19.2 + Vite 7.3 | Blazing-fast SPA with Hot Module Replacement (HMR) |
| **UI Components** | Material UI (MUI v7) | Google Material Design components |
| **HTTP Client (Frontend)**| Axios | Promise-based browser HTTP requests |
| **Browser Extension** | Chrome Manifest V3 | Standard extension architecture with `MutationObserver` |
| **AI Model** | Google Gemini 1.5 Flash | High-speed LLM inference engine |

---

## 📚 Full Documentation Index

Comprehensive guides for development and architecture are located in the [`docs/`](docs/) directory:

| Document | Description |
| :--- | :--- |
| [**01 - Overview**](docs/01-overview.md) | Project purpose, problem statement, and user personas. |
| [**02 - Tech Stack**](docs/02-tech-stack.md) | Deep dive into Java 25, Spring Boot 4, React 19, and Gemini. |
| [**03 - System Architecture**](docs/03-architecture.md) | Component responsibilities, protocols, and architectural diagrams. |
| [**04 - Project Structure**](docs/04-project-structure.md) | File and directory breakdown. |
| [**05 - How It Works**](docs/05-how-it-works.md) | Prompt engineering logic, sequence diagrams, and DOM observation. |
| [**06 - API Documentation**](docs/06-api-documentation.md) | REST contract, headers, response schemas, and errors. |
| [**07 - Database & Privacy**](docs/07-database.md) | Why there is no database and how data is kept ephemeral. |
| [**08 - Important Code**](docs/08-important-code.md) | Code snippets and explanations of core algorithms. |
| [**09 - Setup & Execution**](docs/09-setup.md) | Complete step-by-step local installation manual. |
| [**10 - Testing Guide**](docs/10-testing.md) | Existing tests and recommendations for unit and E2E coverage. |
| [**11 - Problems & Solutions**](docs/11-problems-and-solutions.md) | Bugs identified during audit, root causes, and verified fixes. |
| [**12 - Design Decisions**](docs/12-design-decisions.md) | Trade-offs between proxying vs direct calls, statelessness, etc. |
| [**13 - Future Roadmap**](docs/13-future-improvements.md) | Planned features (streaming replies, extension tone dropdown, caching). |
| [**API Endpoints Reference**](docs/endpoints.md) | Complete cheat sheet of all project endpoints. |
| [**Master Study Guide**](PROJECT-STUDY-GUIDE.md) | Interview preparation and quick-study guide. |

---

## 📤 How to Push Changes to GitHub

To update your GitHub repository so this `README.md` and all frontend/extension code appear on GitHub:

```bash
# 1. Check current status
git status

# 2. Stage all files (README, React frontend, Chrome extension, docs)
git add .

# 3. Commit the changes
git commit -m "Add complete documentation, README, React frontend, and Chrome extension"

# 4. Push to GitHub
git push origin main
```

Once pushed, your GitHub repository homepage (`https://github.com/IndusPorus/Email--Writer`) will render this README with all badges, diagrams, and setup instructions!

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE) (or demo license specified by the author).
