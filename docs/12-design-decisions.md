# 12 - Design Decisions & Trade-Offs

This document explains why we made specific design choices in this project, in very simple English.

---

## 1. Summary of Decisions

| Decision | What we chose | Why we chose it |
| :--- | :--- | :--- |
| **1. Server vs. Direct Calls** | Use a Spring Boot backend server | Keeps your secret Google API key safe from users. |
| **2. Two Frontends** | Chrome Extension + React Web App | Works right inside Gmail, plus works for people not using Gmail. |
| **3. Database** | No database at all (Stateless) | Keeps personal emails private and requires zero database maintenance. |
| **4. Backend HTTP Tool** | Spring `WebClient` | Modern Spring HTTP client that replaces the older `RestTemplate`. |
| **5. Chrome Extension Style** | `content.js` with `MutationObserver` | Directly finds Gmail buttons and compose boxes on the page. |
| **6. Gemini Request Body** | Dynamic Java `Map.of()` | Fast and short code; avoids creating 4 extra Java DTO files. |

---

## 2. Detailed Explanation of Each Decision

---

### Decision 1: Use a Backend Server instead of Direct Client Calls
* **What did we decide?** All requests go through a Spring Boot backend server on port `8080` instead of letting React or the extension call Google Gemini directly.
* **Why?**
  1. **Security:** Browser code is public. If you put your API key in JavaScript, anyone can find it and use up your quota.
  2. **Central Control:** You can change prompt instructions or switch AI models in one place on the backend.
* **Trade-off:**
  - *Advantage:* High security and clean separation.
  - *Disadvantage:* You have to run and host a backend server.

---

### Decision 2: Build Both a Chrome Extension and a React Web App
* **What did we decide?** Build two different ways to use the tool.
* **Why?**
  1. The Chrome extension is the fastest experience for Gmail users.
  2. The React web app lets people using Outlook, Yahoo, or Apple Mail use the tool too.
* **Trade-off:**
  - *Advantage:* Serves all kinds of users.
  - *Disadvantage:* Two frontend codebases to maintain.

---

### Decision 3: No Database (Stateless Design)
* **What did we decide?** We do not save emails or generated replies to disk or a database.
* **Why?**
  1. **Privacy:** User emails are private. By not saving them, we eliminate the risk of database leaks.
  2. **Simplicity:** No need to install, configure, or pay for database servers.
* **Trade-off:**
  - *Advantage:* 100% privacy and zero storage costs.
  - *Disadvantage:* Users cannot look up replies they generated yesterday.

---

### Decision 4: Using WebClient instead of RestTemplate
* **What did we decide?** We use Spring WebFlux `WebClient`.
* **Why?** `RestTemplate` is older and no longer actively improved by Spring. `WebClient` is modern and will make it easy to add live streaming replies in the future.
* **Trade-off:**
  - *Advantage:* Modern and future-proof.
  - *Disadvantage:* Calling `.block()` holds the thread synchronously for now.

---

### Decision 5: Content Script DOM Injection vs. Background Service Worker
* **What did we decide?** Put all DOM logic in `content.js`.
* **Why?** `content.js` has direct access to the Gmail webpage to find compose boxes and read email text.
* **Trade-off:**
  - *Advantage:* Simple single-file implementation.
  - *Disadvantage:* If Gmail changes its internal class names, we may need to update the selectors in `content.js`.

---

### Decision 6: Using Java Maps for Gemini JSON vs. 4 Separate DTO Classes
* **What did we decide?** Built the nested JSON payload using `Map.of("contents", new Object[]{...})`.
* **Why?** Google Gemini requires a deeply nested payload (`contents -> parts -> text`). Building a quick map avoided writing 4 extra boilerplate Java classes.
* **Trade-off:**
  - *Advantage:* Fast, clean, and concise.
  - *Disadvantage:* Less compiler type-checking if Google changes its payload structure.
