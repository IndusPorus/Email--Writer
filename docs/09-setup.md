# 09 - Setup & How to Run the Project

This guide shows you how to install and run the project on your computer, in very simple steps.

---

## 1. What You Need Installed First (Prerequisites)

| Tool | Version Needed | What is it for? |
| :--- | :--- | :--- |
| **Java JDK** | Java 25 (or compatible JDK) | Runs the Spring Boot backend server. |
| **Node.js & npm** | Node v18 or higher | Runs the React web app. |
| **Google Chrome** | Modern Chrome | For running the Gmail extension. |
| **Google Gemini API Key** | Free API Key | Get one free from [Google AI Studio](https://aistudio.google.com/). |

---

## 2. Step 1: Set Your API Key (Environment Variables)

Before starting the backend, set these two environment variables in your terminal:

### On Windows (PowerShell):
```powershell
$env:GEMINI_URL="https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key="
$env:GEMINI_KEY="your_actual_gemini_api_key_here"
```

### On Windows (Command Prompt / CMD):
```cmd
set GEMINI_URL=https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=
set GEMINI_KEY=your_actual_gemini_api_key_here
```

### On Mac / Linux:
```bash
export GEMINI_URL="https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key="
export GEMINI_KEY="your_actual_gemini_api_key_here"
```

---

## 3. Step 2: Start the Java Backend Server

1. Open your terminal and enter the `email-writer` folder:
   ```bash
   cd email-writer
   ```

2. Run the server using Maven:
   * **On Windows:**
     ```cmd
     .\mvnw.cmd spring-boot:run
     ```
   * **On Mac / Linux:**
     ```bash
     ./mvnw spring-boot:run
     ```

3. The server is ready when you see:
   ```text
   Tomcat started on port 8080 (http)
   ```

4. **Test the backend with cURL:**
   ```bash
   curl -X POST http://localhost:8080/api/email/generate -H "Content-Type: application/json" -d "{\"emailContent\": \"Can we meet tomorrow at 10 AM?\", \"tone\": \"Professional\"}"
   ```

---

## 4. Step 3: Start the React Web App

1. Open a **new** terminal window and enter the `email-writer-react` folder:
   ```bash
   cd email-writer-react
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the local web server:
   ```bash
   npm run dev
   ```

4. Open your browser and visit:
   ```
   http://localhost:5173
   ```
5. Paste an email, choose a tone, and click **"Generate Reply"**.

---

## 5. Step 4: Install the Chrome Extension

1. Open Google Chrome and go to `chrome://extensions`.
2. Turn ON **"Developer mode"** (top right toggle switch).
3. Click the **"Load unpacked"** button (top left).
4. Select the folder:
   `c:\Users\mdwiv\OneDrive\Desktop\Email-writer\email-writer ext`
5. Open [Gmail](https://mail.google.com), open any email, and click **Reply**.
6. You will see the **"AI Reply"** button in the bottom toolbar. Click it to generate a reply!
