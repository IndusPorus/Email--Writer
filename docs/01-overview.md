# 01 - Project Overview

## 1. What is this project?
**Email Writer Assistant** is a tool that writes email replies for you using Artificial Intelligence (Google Gemini AI).

It has 3 parts:
1. **A Chrome Extension:** Adds an **"AI Reply"** button directly inside Gmail so you can write replies with one click.
2. **A React Web App:** A simple website where you can paste any email, pick a tone (like *Professional*, *Casual*, or *Friendly*), and get a reply.
3. **A Spring Boot Backend Server:** A Java program that connects safely to Google's Gemini AI to write the reply and send it back to your browser.

---

## 2. What problem does it solve?

* **Replying to emails takes too much time:** Thinking about how to write polite replies to 50 emails a day is tiring and slow.
* **No more copying and pasting between tabs:** Normally, to use AI, you have to copy text from Gmail, open ChatGPT in a new tab, paste the email, write a prompt, copy the answer, and paste it back into Gmail. This project puts the AI button right inside Gmail so it happens automatically.
* **Choosing the right tone:** You can easily pick a tone like *Professional* for work emails or *Friendly* for casual emails.
* **Keeping your AI key secret:** If your browser called Google AI directly, anyone could inspect the webpage and steal your private API key. The backend server keeps your secret key safe.

---

## 3. How the 3 parts work (The 6 Core Questions)

### Part 1: Spring Boot Backend Server
1. **What is it?** A Java web server running on port `8080`.
2. **Why is it needed?** It holds your secret Gemini API key, creates instructions for the AI, and calls Google Gemini safely.
3. **How does it work?** It gets the email text from the frontend, adds instructions like *"write a professional reply"*, calls Google Gemini over the internet, gets the reply text, and sends it back to the browser.
4. **Which files implement it?** [`EmailGeneratorController.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorController.java) and [`EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java).
5. **How does it interact with the rest?** It receives requests from the Chrome Extension and React Web App, and sends requests to Google Gemini AI.
6. **Why this approach?** Keeping the API key on a backend server is much safer than putting it in browser JavaScript where anyone could see it.

---

### Part 2: Chrome Extension
1. **What is it?** A browser plugin that runs inside Gmail (`mail.google.com`).
2. **Why is it needed?** It saves you from switching tabs by putting the AI button directly inside Gmail.
3. **How does it work?** It watches the Gmail page. When you open a reply box, it adds an "AI Reply" button. When you click the button, it reads the email text, asks the backend to generate a reply, and types the reply into your email box.
4. **Which files implement it?** [`manifest.json`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer%20ext/manifest.json) and [`content.js`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer%20ext/content.js).
5. **How does it interact with the rest?** It reads text from the Gmail page and sends it to the Spring Boot backend.
6. **Why this approach?** Putting the button right inside the page gives the fastest and easiest experience for Gmail users.

---

### Part 3: React Web App
1. **What is it?** A simple website running on port `5173`.
2. **Why is it needed?** For people who do not use Gmail (like people using Outlook, Yahoo, or Apple Mail) or who want to test the tool in a normal browser window.
3. **How does it work?** You paste an email into a text box, select a tone from a dropdown, click "Generate Reply", and click a button to copy the answer.
4. **Which files implement it?** [`App.jsx`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer-react/src/App.jsx) and [`main.jsx`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer-react/src/main.jsx).
5. **How does it interact with the rest?** It sends the email text to the Spring Boot backend using Axios (an HTTP tool) and displays the result.
6. **Why this approach?** React makes it easy to update the screen, show loading spinners, and copy text with one click.

---

## 4. Main Features

* **One-Click Gmail Reply:** Click the "AI Reply" button in Gmail and the reply is typed automatically.
* **Auto-Reads Email:** The extension finds the email text in Gmail so you don't have to highlight or copy it.
* **Tone Selection:** Choose from *Professional*, *Casual*, or *Friendly*.
* **No Subject Line in Body:** Tells the AI not to write a subject line inside the reply body.
* **Copy to Clipboard:** The web app has a button to copy the generated reply with one click.
* **100% Privacy:** No emails are saved in a database. Everything is forgotten as soon as the reply is generated.

---

## 5. Simple Workflow Diagram

```mermaid
flowchart LR
    A[User clicks AI button in Gmail or Web App] --> B[Frontend sends email text to Backend]
    B --> C[Backend adds instructions and calls Google Gemini AI]
    C --> D[Google Gemini creates the reply]
    D --> E[Backend sends clean reply text back]
    E --> F[Reply appears in Gmail or on Web App screen]
```
