# 10 - Testing Guide

This document explains what automated tests currently exist in this project and how to run them, in very simple English.

---

## 1. What Tests Do We Have Right Now?

| Part | Test File | Framework | What it does |
| :--- | :--- | :--- | :--- |
| **Backend** | [`EmailWriterApplicationTests.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/test/java/com/email/writer/EmailWriterApplicationTests.java) | JUnit 5 (`@SpringBootTest`) | Checks if the Spring Boot server can start up without crashing. |
| **Frontend** | None | — | Currently no automated tests for the React UI. |
| **Extension** | None | — | Currently no automated browser tests for the Chrome extension. |

---

## 2. Existing Backend Test Code

**File:** [`EmailWriterApplicationTests.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/test/java/com/email/writer/EmailWriterApplicationTests.java)

```java
package com.email.writer;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class EmailWriterApplicationTests {

	@Test
	void contextLoads() {
	}

}
```

* **What does this test?**
  It starts up the Spring Boot application configuration. If any Spring beans cannot be created or if there are syntax errors in configuration files, this test will fail and alert the developer.

---

## 3. How to Run the Tests

From the `email-writer` folder, run:

* **On Windows:**
  ```cmd
  .\mvnw.cmd test
  ```
* **On Mac / Linux:**
  ```bash
  ./mvnw test
  ```

---

## 4. Tests We Should Add in the Future

To make the project even more reliable, we can add:

1. **Service Unit Tests:** Test that `buildPrompt()` formats prompts correctly when different tones (*Professional*, *Casual*, *Friendly*, or empty) are chosen.
2. **JSON Parsing Tests:** Test that `extractResponseContent()` extracts text correctly and does not crash on strange JSON formats.
3. **Mocking Google Gemini:** Use a fake server (`MockWebServer`) to test how the backend handles network timeouts or API errors without spending money or making real API calls.
4. **React Component Tests:** Test that the "Generate Reply" button shows a spinner when clicked and renders the response in the text area.
5. **Extension E2E Tests:** Use a headless browser tool like Playwright to test that the "AI Reply" button is injected into Gmail properly.
