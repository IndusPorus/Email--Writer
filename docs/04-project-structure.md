# 04 - Project Structure

This document explains all the folders and files in your project in very simple English.

---

## 1. Project Folder Layout

```
Email-writer/
│
├── email-writer/                     # [Backend] Java Spring Boot Server
│   ├── mvnw                          # Maven tool to run the backend on Mac/Linux
│   ├── mvnw.cmd                      # Maven tool to run the backend on Windows
│   ├── pom.xml                       # List of Java libraries and dependencies
│   └── src/
│       ├── main/
│       │   ├── java/com/email/writer/
│       │   │   ├── EmailWriterApplication.java      # Starts the Java backend server
│       │   │   └── app/
│       │   │       ├── EmailGeneratorController.java # Receives web requests from browser
│       │   │       ├── EmailGeneratorService.java    # Builds prompts & calls Google Gemini
│       │   │       ├── EmailRequest.java             # Holds incoming email data
│       │   │       └── WebClientConfig.java          # Configures the WebClient tool
│       │   └── resources/
│       │       └── application.properties           # Stores API key and URL settings
│       └── test/
│           └── java/com/email/writer/
│               └── EmailWriterApplicationTests.java  # Basic test to check server startup
│
├── email-writer ext/                 # [Browser Extension] Chrome Plugin for Gmail
│   ├── manifest.json                 # Tells Chrome how to run the extension
│   ├── content.js                    # Injects button into Gmail & calls backend
│   └── content.css                   # Stylesheet for the extension (currently empty)
│
├── email-writer-react/               # [Frontend] React Web Application
│   ├── index.html                    # The HTML page for the React website
│   ├── package.json                  # List of JavaScript libraries needed
│   ├── vite.config.js                # Vite build and development server configuration
│   └── src/
│       ├── main.jsx                  # Starts the React application
│       ├── App.jsx                   # The main screen with text boxes and buttons
│       └── App.css                   # CSS styles for the web page
│
└── docs/                             # All project documentation files
```

---

## 2. Explanation of Important Files

### A. Backend Files (`email-writer/`)

* **[`pom.xml`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/pom.xml)**
  * **What is it?** The shopping list of Java libraries for Maven.
  * **Why is it needed?** Tells Maven to download Spring Boot, WebFlux, Lombok, and Jackson automatically.
* **[`application.properties`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/resources/application.properties)**
  * **What is it?** The settings file for the server.
  * **Why is it needed?** Connects Spring Boot to your environment variables (`GEMINI_URL` and `GEMINI_KEY`) so your secret API key is not hardcoded in Java code.
* **[`EmailWriterApplication.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/EmailWriterApplication.java)**
  * **What is it?** The starting file for the backend.
  * **Why is it needed?** Contains the `main` method that starts the Spring Boot web server on port `8080`.
* **[`EmailGeneratorController.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorController.java)**
  * **What is it?** The web controller (the front door of the backend).
  * **Why is it needed?** Listens for incoming HTTP requests at `/api/email/generate`, receives the email text, asks `EmailGeneratorService` to generate the reply, and sends the answer back.
* **[`EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java)**
  * **What is it?** The brain of the backend.
  * **Why is it needed?** Does 3 main jobs:
    1. Formats the prompt with instructions and tone rules.
    2. Sends the request to Google Gemini AI using `WebClient`.
    3. Reads Google's JSON response using Jackson and extracts the clean text reply.
* **[`EmailRequest.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailRequest.java)**
  * **What is it?** A simple Java object (DTO) that holds `emailContent` and `tone`.
  * **Why is it needed?** So Spring Boot can easily convert incoming JSON into Java variables.
* **[`WebClientConfig.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/WebClientConfig.java)**
  * **What is it?** A configuration helper for `WebClient`.
  * **Why is it needed?** Creates the `WebClient.Builder` so `EmailGeneratorService` can make HTTP calls.

---

### B. Chrome Extension Files (`email-writer ext/`)

* **[`manifest.json`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer%20ext/manifest.json)**
  * **What is it?** The setup file for Google Chrome.
  * **Why is it needed?** Tells Chrome: *"Whenever the user opens `mail.google.com`, load `content.js`."*
* **[`content.js`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer%20ext/content.js)**
  * **What is it?** The JavaScript file that runs inside Gmail.
  * **Why is it needed?** Watches the Gmail page using `MutationObserver`, injects the "AI Reply" button into the toolbar, reads the email you are replying to, calls the backend, and types the reply into your compose box.

---

### C. React Frontend Files (`email-writer-react/`)

* **[`package.json`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer-react/package.json)**
  * **What is it?** The list of JavaScript packages needed for the React web app.
* **[`App.jsx`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer-react/src/App.jsx)**
  * **What is it?** The main screen of the React website.
  * **Why is it needed?** Contains the text area, the tone selector dropdown, the "Generate Reply" button, loading spinner, and the "Copy to Clipboard" button.
* **[`main.jsx`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer-react/src/main.jsx)**
  * **What is it?** Starts the React app and renders it into the browser window.
