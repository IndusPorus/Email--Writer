# Email Writer - Chrome Extension 🧩

A Google Chrome browser extension (**Manifest V3**) that integrates directly with Gmail (`mail.google.com`) to generate AI-assisted replies with a single click.

---

## 🌟 How It Works

1. **DOM Observer (`MutationObserver`):** Listens for Gmail's compose window or reply dialog opening in the DOM.
2. **Button Injection:** Injects a native-styled **"AI Reply"** button directly into Gmail's action toolbar next to the Send button.
3. **Context Scraping:** Automatically extracts the incoming email body text from the active thread.
4. **Backend Communication:** Sends an asynchronous `POST` request to `http://localhost:8080/api/email/generate`.
5. **Direct Insertion:** Injects the AI-generated reply directly into the editable compose area using `document.execCommand('insertText')`.

---

## 🚀 How to Install in Google Chrome

1. Open Google Chrome and enter `chrome://extensions/` in the address bar.
2. Toggle on **Developer mode** in the top-right corner.
3. Click the **Load unpacked** button in the top-left corner.
4. Select this folder (`email-writer ext`).
5. Open [Gmail](https://mail.google.com), open any email, and click **Reply**.
6. The **"AI Reply"** button will appear in the compose toolbar.

---

## ⚠️ Requirements

* The Spring Boot backend service must be running locally on `http://localhost:8080`.
