# Email Writer - Spring Boot Backend API 🚀

The backend gateway service for the **AI Email Writer Assistant** ecosystem. Built with **Spring Boot 4** and **Java 25**, it provides a secure REST API proxy to Google's Gemini Generative Language API.

---

## 🛠️ Tech Stack

* **Language:** Java 25
* **Framework:** Spring Boot 4.0.3 (`spring-boot-starter-web`, `spring-boot-starter-webflux`)
* **HTTP Client:** Spring WebFlux `WebClient`
* **JSON Processing:** Jackson `ObjectMapper` (`tools.jackson.databind`)
* **Boilerplate Reduction:** Project Lombok
* **External AI Service:** Google Gemini 1.5 Flash API

---

## ⚙️ Environment Variables

Before starting the server, configure the required environment variables:

| Variable | Description | Example Value |
| :--- | :--- | :--- |
| `GEMINI_URL` | Base URL of Gemini generateContent endpoint | `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=` |
| `GEMINI_KEY` | Your personal Google Gemini API key | `AIzaSyD...` |

### Setting Environment Variables

* **Windows PowerShell:**
  ```powershell
  $env:GEMINI_URL="https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key="
  $env:GEMINI_KEY="your_api_key_here"
  ```
* **macOS / Linux:**
  ```bash
  export GEMINI_URL="https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key="
  export GEMINI_KEY="your_api_key_here"
  ```

---

## 🚀 How to Run

### Using the Maven Wrapper:

* **Windows:**
  ```cmd
  .\mvnw.cmd spring-boot:run
  ```
* **macOS / Linux:**
  ```bash
  ./mvnw spring-boot:run
  ```

Server will run at **`http://localhost:8080`**.

---

## 📡 API Endpoint

### `POST /api/email/generate`

#### Request:
```json
{
  "emailContent": "Hi, could we meet on Friday at 10 AM?",
  "tone": "Professional"
}
```

#### Response:
```text
Hi,

Thank you for reaching out. Yes, I would be happy to meet with you on Friday at 10 AM...
```

For full system documentation, please refer to the root [README.md](../README.md).
