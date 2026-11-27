# Email Writer - React Web Application 💻

A clean, responsive web application for generating AI-powered email replies. Built with **React 19**, **Vite 7**, **Material UI (MUI v7)**, and **Axios**.

---

## 🌟 Features

* **Original Email Input:** Multiline text field to paste or draft incoming email text.
* **Tone Selector:** Dropdown to select the tone of the reply (*Professional*, *Casual*, *Friendly*, or *None*).
* **Generation State:** Visual loading spinner (`CircularProgress`) while awaiting the AI reply.
* **Output Preview & One-Click Copy:** Read-only preview text field with a "Copy to Clipboard" button utilizing the browser's Clipboard API.

---

## 🛠️ Tech Stack

* **Framework:** React 19.2.0
* **Build Tool:** Vite 7.3.1
* **UI Components:** Material UI (`@mui/material` 7.3.8, `@emotion/react`, `@emotion/styled`)
* **HTTP Client:** Axios 1.13.5

---

## 🚀 How to Run

1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Start Development Server:**
   ```bash
   npm run dev
   ```

3. Open your browser and navigate to:
   ```text
   http://localhost:5173
   ```

---

## ⚙️ Configuration

The frontend connects to the local Spring Boot backend API:
```text
POST http://localhost:8080/api/email/generate
```
Make sure the backend server is running before generating replies.
