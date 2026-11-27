# 05 - How It Works

This document walks through the exact step-by-step process of what happens when a user asks for an email reply, in very simple English.

---

## 1. Flow A: Using the Chrome Extension inside Gmail

```mermaid
flowchart TD
    A[1. You open Gmail in Chrome] --> B[2. content.js starts watching the webpage]
    B --> C[3. You click 'Reply' on an email]
    C --> D[4. Compose box appears on screen]
    D --> E[5. content.js detects compose box & injects 'AI Reply' button]
    E --> F[6. You click 'AI Reply']
    F --> G[7. content.js reads the email text from the screen]
    G --> H[8. Sends HTTP POST to localhost:8080/api/email/generate]
    H --> I[9. Spring Boot backend builds prompt & calls Google Gemini AI]
    I --> J[10. Gemini generates reply & sends back JSON]
    J --> K[11. Backend extracts clean text & returns to extension]
    K --> L[12. content.js types the reply directly into Gmail compose box!]
```

### Detailed Steps:
1. When you open `https://mail.google.com`, Chrome loads `content.js`.
2. `content.js` uses `MutationObserver` to watch the webpage for changes.
3. You open an email and click "Reply".
4. The observer detects that a compose window opened. It waits half a second (500 milliseconds) for Gmail to finish drawing the toolbar.
5. It adds a button labeled **"AI Reply"** next to the Send button.
6. You click **"AI Reply"**. The button changes to `"Generating..."` and disables itself so you don't click twice.
7. `getEmailContent()` reads the text of the email you are replying to.
8. It sends a `fetch` POST request to `http://localhost:8080/api/email/generate` with the email text and `tone: "professional"`.
9. The Spring Boot backend adds instructions and sends the prompt to Google Gemini AI.
10. Gemini writes the reply.
11. The backend pulls out the clean text from Google's response and sends it back with HTTP 200 OK.
12. `content.js` finds your compose text box, focuses it, and runs `document.execCommand('insertText', false, reply)` to type the reply into the draft.
13. The button text changes back to `"AI Reply"`. You are ready to review and send!

---

## 2. Flow B: Using the Standalone React Web App

```mermaid
flowchart TD
    A[1. User opens http://localhost:5173] --> B[2. User pastes email text into text box]
    B --> C[3. User picks a Tone: Professional / Casual / Friendly]
    C --> D[4. User clicks 'Generate Reply']
    D --> E[5. React shows a loading spinner]
    E --> F[6. Axios sends HTTP POST to localhost:8080/api/email/generate]
    F --> G[7. Backend formats prompt & calls Google Gemini AI]
    G --> H[8. Gemini generates reply & returns JSON]
    H --> I[9. Backend extracts plain text & returns to React]
    I --> J[10. React hides spinner & displays reply in text box]
    J --> K[11. User clicks 'Copy to Clipboard' button]
```

### Detailed Steps:
1. You open the web dashboard in your browser.
2. You paste the email you received into the "Original Email Content" box.
3. You choose an optional tone from the dropdown (*Professional*, *Casual*, or *Friendly*).
4. You click **"Generate Reply"**.
5. React sets `loading = true`, which shows a spinning wheel inside the button and disables it.
6. Axios sends a POST request with `{ emailContent, tone }` to `http://localhost:8080/api/email/generate`.
7. The Spring Boot backend formats the prompt, talks to Google Gemini, and pulls out the reply text.
8. The backend returns the clean reply string.
9. React receives the string, sets `loading = false` to hide the spinner, and shows the reply in a text area.
10. You click **"Copy to Clipboard"** to copy the text so you can paste it anywhere.

---

## 3. Important Code Details

---

### A. How the Prompt is Built (`buildPrompt`)
In [`EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java#L69-L81):

```java
private String buildPrompt(EmailRequest emailRequest) {
    StringBuilder prompt = new StringBuilder();
    prompt.append("Generate a professional email reply for the following email content. Please do not generate a subject line. ");

    if (emailRequest.getTone() != null && !emailRequest.getTone().isEmpty()) {
        prompt.append("Use a ").append(emailRequest.getTone()).append(" tone. ");
    }

    prompt.append("\nOriginal email:\n")
            .append(emailRequest.getEmailContent());

    return prompt.toString();
}
```

* **What this does:**
  1. Tells the AI: *"Write a professional email reply."*
  2. Tells the AI: *"Please do not generate a subject line."* (So we don't get unwanted `Subject:` text in our email body).
  3. If you picked a tone, it adds: *"Use a [tone] tone."*
  4. Appends the original email text.

---

### B. How the Reply is Extracted from JSON (`extractResponseContent`)
In [`EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java#L52-L67):

```java
private String extractResponseContent(String response) {
    try {
        ObjectMapper mapper = new ObjectMapper();
        JsonNode rootNode = mapper.readTree(response);
        return rootNode.path("candidates")
                .get(0)
                .path("content")
                .path("parts")
                .get(0)
                .path("text")
                .asText();
    } catch (Exception e) {
        return "Error processing request: " + e.getMessage();
    }
}
```

* **What this does:**
  Google sends back a big nested JSON object. This method walks down:
  `rootNode -> candidates -> first candidate (0) -> content -> parts -> first part (0) -> text`
  and extracts just the clean string.

---

### C. How Text is Typed into Gmail (`document.execCommand`)
In [`content.js`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer%20ext/content.js#L81-L89):

```javascript
const composeBox = document.querySelector('[role="textbox"][g_editable="true"]');
if (composeBox) {
    composeBox.focus();
    document.execCommand('insertText', false, generatedReply);
}
```

* **What this does:**
  Instead of replacing the HTML directly (which breaks Gmail's editor), `document.execCommand('insertText')` simulates real typing. This keeps Gmail's undo history (`Ctrl+Z`) working and triggers Gmail to save your draft automatically.
