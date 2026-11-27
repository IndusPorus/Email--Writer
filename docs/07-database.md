# 07 - Database & Data Storage
This document explains how this project handles data storage, in very simple English.
---
## 1. Does this project use a database?

> **No. This project does NOT use any database.**
>
> There is no SQL database (like PostgreSQL or MySQL) and no NoSQL database (like MongoDB or Redis).

---

## 2. Why is there NO database? (The 6 Questions)

1. **What is it?** A stateless system that does not save user data to disk.
2. **Why is it needed?**
   * **User Privacy:** Emails often contain private or sensitive information. If we do not save emails on disk, nobody can hack or steal them from a database.
   * **Simple to Run:** You don't need to install or configure any database servers to run the project.
   * **Zero Cost:** No database hosting fees.
3. **How does it work?** Data is held in computer RAM only for the few seconds while the reply is being generated. Once the reply is sent back to the user, the data is automatically erased by Java's Garbage Collector.
4. **Which files implement it?** Handled naturally in [`EmailGeneratorController.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorController.java) and [`EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java).
5. **How does it interact with the rest?** Each request is independent. The server does not remember who you are or what emails you sent earlier.
6. **Why this approach?** For an instant email reply generator, storing past emails is unnecessary and creates privacy risks.

---

## 3. What Happens to Data in Memory

```mermaid
flowchart TD
    Browser[Browser sends email text] --> Request[Temporary EmailRequest object in RAM]
    Request --> Prompt[Temporary prompt string in RAM]
    Prompt --> Gemini[Google Gemini processes the request]
    Gemini --> Reply[Generated reply returned to the backend]
    Reply --> Client[Backend returns the reply to the browser]
    Client --> GC[Temporary objects become eligible for garbage collection]

    classDef memory fill:#e8f0fe,stroke:#4f6bed,color:#1f2937
    class Request,Prompt,Reply memory
```

---

## 4. What If We Want a Database in the Future?

If we ever want to add features like **user accounts** or **viewing past email replies**, we could add a database like PostgreSQL with tables like:

* **Users Table:** To store username and password.
* **History Table:** To store the original email snippet, the generated reply, the tone used, and the date/time.
