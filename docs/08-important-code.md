# 08 - Important Code Deep Dive

This document explains the most important pieces of code in this project, in very simple English.

---

## 1. Backend Core Code

---

### A. The Main Generator Function (`generateEmailReply`)
* **File:** [`email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java#L25-L50)

```java
public String generateEmailReply(EmailRequest emailRequest){
    // 1. Build the prompt text
    String prompt = buildPrompt(emailRequest);

    // 2. Wrap the prompt in the JSON format Google expects
    Map<String, Object> requestBody = Map.of(
            "contents", new Object[]{
                    Map.of("parts", new Object[]{
                            Map.of("text", prompt)
                    })
            }
    );

    // 3. Send HTTP request to Google Gemini and wait for answer
    String response = webClient.post()
            .uri(geminiApiUrl + geminiApiKey)
            .header("Content-Type","application/json")
            .bodyValue(requestBody)
            .retrieve()
            .bodyToMono(String.class)
            .block();

    // 4. Extract clean text from Google's response and return it
    return extractResponseContent(response);
}
```

* **What does it do?** It runs the whole reply process on the backend: formats the prompt, sends it to Google Gemini, and returns the clean text.
* **Why do we need it?** It is the main bridge between your web app and Google's AI.
* **How does it work?**
  1. Calls `buildPrompt()` to create the instructions.
  2. Wraps the prompt into a Map structure matching Google's format.
  3. Uses `webClient` to send the data to Google.
  4. Calls `extractResponseContent()` to pull out the reply text.
* **Who calls it?** `EmailGeneratorController.generateEmail()`.
* **What does it return?** A clean `String` with the AI reply.

---

### B. Prompt Builder (`buildPrompt`)
* **File:** [`email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java#L69-L81)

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

* **What does it do?** Creates the prompt string with instructions and tone rules.
* **Why do we need it?** Without clear instructions, the AI might write a subject line or use the wrong tone.
* **Who calls it?** `generateEmailReply()`.
* **What does it return?** A single `String` containing all instructions and the original email.

---

### C. Extracting Text from JSON (`extractResponseContent`)
* **File:** [`email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java#L52-L67)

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

* **What does it do?** Reads Google's JSON response and pulls out just the reply text.
* **Why do we need it?** Google sends back lots of metadata like token counts and safety scores. We only want the reply text.
* **Who calls it?** `generateEmailReply()`.
* **What does it return?** The extracted reply `String`.

---

## 2. Chrome Extension Core Code

### A. Watching for Gmail Compose Box (`MutationObserver`)
* **File:** [`email-writer ext/content.js`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer%20ext/content.js#L102-L121)

```javascript
const observer = new MutationObserver((mutations) => {
    for(const mutation of mutations) {
        const addedNodes = Array.from(mutation.addedNodes);
        const hasComposeElements = addedNodes.some(node =>
            node.nodeType === Node.ELEMENT_NODE && 
            (node.matches('.aDh, .btC, [role="dialog"]') || node.querySelector('.aDh, .btC, [role="dialog"]'))
        );

        if (hasComposeElements) {
            console.log("Compose Window Detected");
            setTimeout(injectButton, 500);
        }
    }
});

observer.observe(document.body, { childList: true, subtree: true });
```

* **What does it do?** Watches the Gmail webpage and adds the "AI Reply" button whenever a compose window opens.
* **Why do we need it?** Gmail does not reload the page when you click Reply. The compose box is added dynamically by JavaScript.
* **Who calls it?** The Chrome browser automatically whenever the page changes.

---

### B. Typing Reply into Compose Box (`document.execCommand`)
* **File:** [`email-writer ext/content.js`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer%20ext/content.js#L81-L89)

```javascript
const composeBox = document.querySelector('[role="textbox"][g_editable="true"]');
if (composeBox) {
    composeBox.focus();
    document.execCommand('insertText', false, generatedReply);
}
```

* **What does it do?** Types the generated reply into Gmail's compose box.
* **Why do we need it?** Direct HTML replacement breaks Gmail's editor. `execCommand` acts like real typing and keeps `Ctrl+Z` (Undo) working.

---

## 3. React Frontend Core Code

---

### React Form Submission (`handleSubmit`)
* **File:** [`email-writer-react/src/App.jsx`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer-react/src/App.jsx#L24-L40)

```javascript
const handleSubmit = async () => {
  setLoading(true);
  setError('');
  try {
    const response = await axios.post("http://localhost:8080/api/email/generate", {
      emailContent,
      tone 
    });
    setGeneratedReply(typeof response.data === 'string' ? response.data : JSON.stringify(response.data));
  } catch(error) {
    setError('Failed to generate email reply. Please try again');
    console.error(error);
  } finally {
    setLoading(false);
  }
};
```

* **What does it do?** Shows the loading spinner, sends data to the backend, and displays the reply.
* **Why do we need it?** Connects user input to the backend and updates the React screen.
* **Who calls it?** The "Generate Reply" button `onClick` event.
