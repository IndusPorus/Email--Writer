# 06 - API Documentation

This document explains the web API endpoint used by this project in plain, simple English.

---

## 1. What API endpoint does this project have?

The backend has one main endpoint:

```
POST http://localhost:8080/api/email/generate
```

---

## 2. Request–Response Flow

```mermaid
sequenceDiagram
    participant Client as React App or Chrome Extension
    participant Controller as EmailGeneratorController
    participant Service as EmailGeneratorService
    participant Gemini as Google Gemini AI

    Client->>Controller: POST /api/email/generate\n{ emailContent, tone }
    Controller->>Service: generateEmailReply(emailRequest)
    Service->>Gemini: POST formatted prompt
    Gemini-->>Service: Generated reply in JSON
    Service-->>Controller: Clean reply text
    Controller-->>Client: 200 OK (text/plain reply)
```

---

## 3. API Endpoint Breakdown (The 6 Questions)

1. **What is it?** A web address on your backend server that accepts email text and returns an AI-generated reply.
2. **Why is it needed?** It gives both the React web app and the Chrome extension a single place to ask for email replies without exposing secret API keys.
3. **How does it work?** 
   - Receives JSON data with `emailContent` and `tone`.
   - Passes it to `EmailGeneratorService`.
   - Sends prompt to Google Gemini AI.
   - Extracts the plain text reply from Google's response.
   - Returns the reply with HTTP status `200 OK`.
4. **Which files implement it?**
   - Controller: [`EmailGeneratorController.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorController.java#L15-L19)
   - Service: [`EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java#L25-L50)
   - DTO: [`EmailRequest.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailRequest.java)
5. **How does it interact with the rest?** It is called by React's `App.jsx` (via Axios) and the Chrome extension's `content.js` (via `fetch`).
6. **Why this approach?** Keeping the API simple with plain text responses makes it very easy for any frontend to consume.

---

## 4. What to Send (Request)

### Headers
* `Content-Type: application/json`

### Body Fields (`EmailRequest`)
| Field | Type | Required? | Description | Example |
| :--- | :--- | :--- | :--- | :--- |
| `emailContent` | `String` | **Yes** | The text of the email you want to reply to. | `"Can we meet tomorrow at 10 AM?"` |
| `tone` | `String` | No | The tone you want for the reply (*Professional*, *Casual*, *Friendly*). | `"Professional"` |

### Example Request Body (JSON)
```json
{
  "emailContent": "Hi Alex,\nAre you available for a quick project sync tomorrow morning?\nThanks,\nSarah",
  "tone": "Professional"
}
```

---

## 5. What You Get Back (Response)

### Success Response
* **HTTP Status Code:** `200 OK`
* **Content-Type:** `text/plain`

### Example Response Body
```text
Hi Sarah,

Thank you for reaching out. Yes, I am available tomorrow morning for a quick sync. Please let me know what time works best for you.

Best regards,
Alex
```

---

## 6. What Happens When Things Go Wrong (Errors)

| Error Scenario | HTTP Status | What happens | Why it happens |
| :--- | :--- | :--- | :--- |
| **Invalid JSON Sent** | `400 Bad Request` | Spring default error page | The client sent malformed JSON that cannot be parsed. |
| **Backend Cannot Reach Gemini** | `500 Server Error` | Spring exception page | The backend has no internet, bad URL, or invalid API key. |
| **Gemini JSON Parsing Issue** | `200 OK` *(with error text)* | `"Error processing request: ..."` | The JSON parser failed to read Google's response tree. |

---

## 7. How the Backend Calls Google Gemini

Behind the scenes, the backend sends this request to Google:
* **URL:** `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=YOUR_API_KEY`
* **Method:** `POST`
* **Payload sent to Google:**
  ```json
  {
    "contents": [
      {
        "parts": [
          {
            "text": "Generate a professional email reply for the following email content. Please do not generate a subject line. Use a Professional tone. \nOriginal email:\n<USER_EMAIL_TEXT>"
          }
        ]
      }
    ]
  }
  ```
