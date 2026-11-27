# API Endpoints Reference

This document provides a complete list and technical reference of all internal and external endpoints utilized across the **Email-writer** project.

---

## 📋 Endpoints Overview Table

| Endpoint | Method | Base URL / Host | Component / Controller | Purpose | Called By |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`/api/email/generate`** | `POST` | `http://localhost:8080` | `EmailGeneratorController` | Generates context-aware, tone-adjusted AI email replies | React Web App (`App.jsx`), Chrome Extension (`content.js`) |
| **`Gemini generateContent`** | `POST` | `https://generativelanguage.googleapis.com` | `EmailGeneratorService` (via `WebClient`) | Upstream Google Gemini LLM API for inference | Backend Service |
| **Web Frontend Root (`/`)** | `GET` | `http://localhost:5173` | React / Vite Dev Server | Serves the standalone web application UI | Web Browser |
| **Gmail Web App (`/*`)** | `GET` | `https://mail.google.com` | Chrome Extension Target | Injects AI button into compose toolbar | Web Browser / Chrome Extension |

---

## 1. Backend REST API: Generate Email Reply

### Endpoint Metadata
* **Route:** `/api/email/generate`
* **Full URL:** `http://localhost:8080/api/email/generate`
* **HTTP Method:** `POST`
* **Content-Type:** `application/json`
* **Produces:** `text/plain` (or string payload)
* **CORS Policy:** `@CrossOrigin(origins = "* ")` (Allows cross-origin requests from both the React frontend on port `5173` and Gmail on `mail.google.com`)

### Implementation Source References
* **Controller Class:** [`EmailGeneratorController.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorController.java#L15-L19)
* **Service Class:** [`EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java#L25-L50)
* **Request DTO:** [`EmailRequest.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailRequest.java)

---

### Request Details

#### Headers
| Header | Value | Required | Description |
| :--- | :--- | :--- | :--- |
| `Content-Type` | `application/json` | Yes | Specifies JSON payload format |

#### Request Body (`EmailRequest` DTO)
| Field | Type | Required | Description | Allowed / Example Values |
| :--- | :--- | :--- | :--- | :--- |
| `emailContent` | `String` | **Yes** | The raw body text of the original incoming email | `"Can we reschedule our sync to tomorrow at 2 PM?"` |
| `tone` | `String` | **No** | Tone guideline to influence reply phrasing | `"Professional"`, `"Casual"`, `"Friendly"`, or empty/omitted |

#### Example Request Payloads

##### Example A: With Tone
```json
{
  "emailContent": "Hi John,\nCould you please send over the latest financial reports by 5 PM?\nThanks,\nSarah",
  "tone": "Professional"
}
```

##### Example B: Without Tone
```json
{
  "emailContent": "Hi Team, the standup is postponed to 11 AM.",
  "tone": ""
}
```

---

### Response Details

#### Success Response
* **HTTP Status:** `200 OK`
* **Content-Type:** `text/plain;charset=UTF-8`

##### Example Response Body:
```text
Hi Sarah,

I have received your request. I am reviewing the final figures and will have the reports sent to you before 5 PM today.

Best regards,
John
```

---

### Error Responses

| Status Code | Scenario | Response Content / Behavior | Root Cause |
| :--- | :--- | :--- | :--- |
| **`400 Bad Request`** | Malformed JSON in request body | Spring Boot default error response | Jackson failed to deserialize request payload |
| **`500 Internal Server Error`** | Network failure or invalid credentials | Spring Boot default exception response | Backend cannot reach Google Gemini API, or API key missing |
| **`200 OK` *(Error String)*** | Upstream Gemini parsing failure | `"Error processing request: <error_message>"` | Caught in `extractResponseContent()` and returned as text |

---

### Ready-to-Run Code Examples

#### cURL (Terminal / Bash)
```bash
curl -X POST http://localhost:8080/api/email/generate \
  -H "Content-Type: application/json" \
  -d '{
    "emailContent": "Hi, could we meet on Friday at 10 AM?",
    "tone": "Professional"
  }'
```

#### Windows PowerShell
```powershell
$body = @{
    emailContent = "Hi, could we meet on Friday at 10 AM?"
    tone         = "Professional"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:8080/api/email/generate" `
  -Method Post `
  -ContentType "application/json" `
  -Body $body
```

#### JavaScript (Fetch API) — As used in Chrome Extension
```javascript
const response = await fetch('http://localhost:8080/api/email/generate', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify({
        emailContent: "Can we review the PR this afternoon?",
        tone: "professional"
    })
});

const generatedReply = await response.text();
console.log(generatedReply);
```

#### JavaScript (Axios) — As used in React Frontend
```javascript
import axios from 'axios';

const response = await axios.post("http://localhost:8080/api/email/generate", {
    emailContent: "Can we review the PR this afternoon?",
    tone: "Professional"
});

console.log(response.data);
```

---

## 2. External Upstream API: Google Gemini Generative AI

### Endpoint Metadata
* **Route:** `/v1beta/models/gemini-1.5-flash:generateContent`
* **Target Host:** `https://generativelanguage.googleapis.com`
* **Full URL Pattern:** `${gemini.api.url}${gemini.api.key}`
* **Configuration Properties:**
  * `gemini.api.url` (maps to environment variable `GEMINI_URL`)
  * `gemini.api.key` (maps to environment variable `GEMINI_KEY`)
* **HTTP Method:** `POST`
* **Caller:** [`EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java#L40-L46) using Spring WebFlux `WebClient`

### Request Structure sent to Gemini
```json
{
  "contents": [
    {
      "parts": [
        {
          "text": "Generate a professional email reply for the following email content. Please do not generate a subject line. Use a Professional tone. \nOriginal email:\n<USER_EMAIL_CONTENT>"
        }
      ]
    }
  ]
}
```

### Response Structure returned by Gemini
```json
{
  "candidates": [
    {
      "content": {
        "parts": [
          {
            "text": "Hi,\n\nI would be happy to meet with you on Friday at 10 AM...\n"
          }
        ],
        "role": "model"
      },
      "finishReason": "STOP"
    }
  ]
}
```

---

## 3. Client Application Hosts & Routes

| Client | Type | Local Host / Route | Description |
| :--- | :--- | :--- | :--- |
| **React Web App** | Single Page Application (SPA) | `http://localhost:5173/` | Local development web interface powered by Vite. Contains input fields, tone dropdown, and response clipboard controls. |
| **Chrome Extension** | Content Script | Injected into `*://mail.google.com/*` | Background observer matches Gmail compose windows and communicates with `http://localhost:8080/api/email/generate`. |

---

## 4. End-to-End Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant UI as Client (React :5173 / Extension on Gmail)
    participant Backend as Spring Boot (:8080)
    participant Gemini as Google Gemini API

    UI->>Backend: POST /api/email/generate (JSON: emailContent, tone)
    Backend->>Backend: Format prompt & construct Gemini payload
    Backend->>Gemini: POST /v1beta/models/gemini-1.5-flash:generateContent?key={KEY}
    Gemini-->>Backend: 200 OK (JSON with candidates)
    Backend->>Backend: Extract candidates[0].content.parts[0].text
    Backend-->>UI: 200 OK (Clean reply string)
    UI->>UI: Render in React UI or insert into Gmail compose textbox
```
