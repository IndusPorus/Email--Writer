# 03 - System Architecture

This document explains how all the parts of the project connect and work together, in very simple English.

---

## 1. How the System is Built

The project is built in 3 simple layers:

```
[ 1. Frontend Layer: Gmail Chrome Extension or React Web App ]
                            │
                            ▼ (Sends email text over HTTP)
[ 2. Backend Layer: Java Spring Boot Server on Port 8080 ]
                            │
                            ▼ (Sends prompt + Secret Key over HTTPS)
[ 3. AI Layer: Google Gemini 1.5 Flash Cloud ]
```

### Why do we need a Backend Server in the middle?
Why not let the browser call Google Gemini directly?

1. **Security (Protecting your Secret Key):** If you put your Gemini API key inside JavaScript in the browser, anyone can open browser tools and steal your key. The backend keeps your key secret and safe.
2. **One Place for Prompt Rules:** All instructions (like *"write in a professional tone"* and *"do not write a subject line"*) stay in one place on the backend.
3. **Easy to Change AI Providers:** If you want to switch from Google Gemini to ChatGPT or Claude later, you only change the backend code. You don't have to touch the Chrome extension or React app.

---

## 2. Architecture Diagram

```mermaid
graph TD
    subgraph Clients["1. What the User Uses"]
        ReactApp["React Web App<br/>(localhost:5173)"]
        ChromeExt["Gmail Chrome Extension<br/>(mail.google.com)"]
    end

    subgraph BackendGateway["2. Your Backend Server (localhost:8080)"]
        Controller["EmailGeneratorController<br/>(Receives Web Requests)"]
        Service["EmailGeneratorService<br/>(Builds Prompt & Calls AI)"]
        Props["application.properties<br/>(Stores API Key & URL)"]
    end

    subgraph ExternalService["3. Google Cloud"]
        GeminiAPI["Google Gemini AI<br/>(generativelanguage.googleapis.com)"]
    end

    ReactApp -->|"1. Sends Email Text & Tone"| Controller
    ChromeExt -->|"1. Sends Email Text & Tone"| Controller
    Controller -->|"2. Passes Data to Service"| Service
    Service -.->|"Reads Secret Key"| Props
    Service -->|"3. Calls AI with Prompt + Key"| GeminiAPI
    GeminiAPI -->|"4. Sends Back Raw JSON"| Service
    Service -->|"5. Extracts Clean Text"| Controller
    Controller -->|"6. Returns Reply Text"| ReactApp
    Controller -->|"6. Returns Reply Text"| ChromeExt
```

---

## 3. The 3 Main Parts

### 1. React Web App (`email-writer-react`)
* **What it does:** Shows a web page on `http://localhost:5173` where anyone can paste an email, pick a tone, and get an AI reply with a copy button.
* **Who it is for:** Anyone who does not use Gmail (like people using Outlook or Apple Mail).

### 2. Chrome Extension (`email-writer ext`)
* **What it does:** Injects an "AI Reply" button inside Gmail (`mail.google.com`). When you click it, it automatically grabs the email text, gets the reply from the backend, and types it into your compose box.
* **Who it is for:** Gmail users who want fast, one-click replies without switching tabs.

### 3. Spring Boot Backend (`email-writer`)
* **What it does:** Listens on `http://localhost:8080/api/email/generate`. It takes the email text, formats the prompt instructions, sends it to Google Gemini, pulls out the clean reply text from Google's response, and returns it.

---

## 4. How the Parts Talk to Each Other

| Sender | Receiver | How they talk | What data is sent |
| :--- | :--- | :--- | :--- |
| **React Web App** | Backend Server | HTTP POST (Axios) | `{"emailContent": "...", "tone": "..."}` |
| **Chrome Extension** | Backend Server | HTTP POST (`fetch`) | `{"emailContent": "...", "tone": "professional"}` |
| **Backend Server** | Google Gemini AI | HTTPS POST (`WebClient`) | Formatted prompt text + secret API key |
| **Google Gemini AI** | Backend Server | HTTPS Response | Nested JSON containing the AI reply |
| **Backend Server** | React / Extension | HTTP 200 OK | Plain text string with the final reply |

---

## 5. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant Frontend as Chrome Ext / React Web
    participant Backend as Spring Boot Backend
    participant Gemini as Google Gemini AI

    User->>Frontend: Clicks "AI Reply" or "Generate Reply"
    Frontend->>Backend: POST /api/email/generate { emailContent, tone }
    Note over Backend: 1. Builds prompt with tone rules
    Note over Backend: 2. Puts prompt in Gemini JSON format
    Backend->>Gemini: POST to Google with Secret API Key
    Gemini-->>Backend: Returns JSON with AI answer
    Note over Backend: 3. Extracts clean reply text from JSON
    Backend-->>Frontend: Returns clean reply text (HTTP 200 OK)
    Frontend->>User: Types reply in Gmail or shows on screen!
```
