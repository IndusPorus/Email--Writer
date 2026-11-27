# 02 - Technology Stack

Here is a list of all the tools and technologies used in this project, explained in very simple English.

---

## 1. Summary Table

| Technology | Where it is used | Why we use it | Simple explanation |
| :--- | :--- | :--- | :--- |
| **Java 25** | Backend server (`email-writer`) | Main programming language for the server. | A popular, fast, and reliable language used to build backend servers. |

| **Spring Boot 4.0.3** | Backend server (`email-writer`) | Runs the web server and handles web requests. | A Java framework that starts a web server and connects all Java code easily. |

| **Spring WebClient** | Backend (`EmailGeneratorService.java`) | Makes internet requests to Google Gemini AI. | A tool inside Java that works like a web browser to send and receive data from other websites. |

| **Jackson Databind** | Backend (`EmailGeneratorService.java`) | Reads Google's JSON response. | A tool that takes raw text from Google and turns it into Java data so we can grab the reply text. |

| **Project Lombok** | Backend (`EmailRequest.java`, Controller) | Removes boring repetitive code. | Automatically writes getters, setters, and constructors for us behind the scenes. |
| **React 19** | Web App (`email-writer-react`) | Builds the web page user interface. | A JavaScript library that makes it easy to update what is on the screen when buttons are clicked. |

| **Vite 7** | Web App (`email-writer-react`) | Runs the local frontend dev server and packages code. | A fast tool that runs your React app locally while you are writing code. |

| **Material UI (MUI)** | Web App (`App.jsx`) | Provides ready-made buttons and input boxes. | A library of pre-designed buttons, text boxes, and loading spinners so we don't have to write custom CSS. |

| **Axios** | Web App (`App.jsx`) | Sends data from React to Spring Boot. | A simple JavaScript tool used to make HTTP requests from a web browser. |

| **Chrome Extension (Manifest V3)** | Browser Extension (`email-writer ext`) | Chrome extension system. | Rules and files that let our code run inside Google Chrome. |

| **Vanilla JavaScript & DOM** | Browser Extension (`content.js`) | Finds elements in Gmail and adds the button. | Regular browser JavaScript that finds things on the webpage without needing heavy libraries. |

| **Google Gemini AI (1.5 Flash)** | Cloud AI Service | The AI brain that writes the email replies. | Google's AI model that reads the incoming email and creates a helpful reply. |

| **Maven Wrapper (`mvnw`)** | Backend (`email-writer`) | Downloads libraries and runs the Java code. | A build tool that automatically downloads all Java libraries and starts the server. |

---

## 2. Deep Dive into Each Technology (The 6 Questions)

---

### A. Java 25 & Spring Boot

1. **What is it?** The programming language and framework that runs the backend web server.
2. **Why is it needed?** It listens for requests from the browser on port `8080`, builds the prompt, and talks to Google AI safely.
3. **How does it work?** When you start the app, Spring Boot starts an internal web server (Tomcat). When a user clicks a button, Spring Boot receives the request and runs our Java functions.
4. **Which files implement it?** [`pom.xml`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/pom.xml) and [`EmailWriterApplication.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/EmailWriterApplication.java).
5. **How does it interact with the rest?** It is the middleman between your browser and Google Gemini AI.
6. **Why this approach?** Spring Boot makes it very easy to create secure web APIs and handle errors cleanly.

---

### B. Spring WebClient

1. **What is it?** A tool inside Spring used to make HTTP requests to other servers.
2. **Why is it needed?** Our Java backend needs a way to send the email text to Google's Gemini server over the internet.
3. **How does it work?** It takes the prompt, attaches the secret API key, sends an HTTP POST request to Google Gemini, and waits for the response.
4. **Which files implement it?** [`WebClientConfig.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/WebClientConfig.java) and [`EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java).
5. **How does it interact with the rest?** It sends data out to Google Gemini and brings the response back into our Java code.
6. **Why this approach?** It is Spring's modern replacement for the older `RestTemplate`.

---

### C. Jackson Databind (`ObjectMapper` & `JsonNode`)

1. **What is it?** A Java library for reading and writing JSON data.
2. **Why is it needed?** Google Gemini sends back a big, complicated piece of JSON with many nested levels. We only need the actual reply text inside it.
3. **How does it work?** It turns the JSON text into a tree of nodes so we can write `root.path("candidates").get(0)...` to grab the text easily.
4. **Which files implement it?** [`EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java#L52-L67).
5. **How does it interact with the rest?** It cleans the raw response from Google and passes the pure reply text to the controller.
6. **Why this approach?** It avoids creating multiple complex Java helper classes just to read a single text field from Google's response.

---

### D. Project Lombok

1. **What is it?** A helper tool for Java that writes code for you automatically.
2. **Why is it needed?** In normal Java, you have to write dozens of lines of getters, setters, and constructors. Lombok writes them automatically with simple tags like `@Data`.
3. **How does it work?** When you compile your code, Lombok adds the getter and setter methods into your `.class` files.
4. **Which files implement it?** [`EmailRequest.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailRequest.java) and [`EmailGeneratorController.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorController.java).
5. **How does it interact with the rest?** It lets other classes call methods like `emailRequest.getEmailContent()`.
6. **Why this approach?** It keeps our code short and clean.

---

### E. React 19 & Vite 7

1. **What is it?** The frontend library and build tool for the web dashboard.
2. **Why is it needed?** It gives users an easy website to test the email writer if they are not using Gmail.
3. **How does it work?** React stores what you type in variables called "state". When you click the button, it shows a loading spinner, calls the backend, and shows the result when ready.
4. **Which files implement it?** [`App.jsx`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer-react/src/App.jsx) and [`main.jsx`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer-react/src/main.jsx).
5. **How does it interact with the rest?** Sends HTTP requests to the Spring Boot backend on port `8080`.
6. **Why this approach?** React and Vite make it very fast to build interactive web pages.

---

### F. Material UI (MUI)

1. **What is it?** A collection of pre-made Google-style buttons, text boxes, and dropdowns.
2. **Why is it needed?** It makes the web page look neat and professional without spending hours writing custom CSS.
3. **How does it work?** We import components like `<TextField />`, `<Button />`, and `<CircularProgress />` into our React code.
4. **Which files implement it?** [`App.jsx`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer-react/src/App.jsx).
5. **How does it interact with the rest?** Renders the form inputs and buttons on the screen.
6. **Why this approach?** Saves time and provides built-in accessibility.

---

### G. Chrome Extension (Manifest V3 & `MutationObserver`)

1. **What is it?** A browser plugin that runs a JavaScript file inside Gmail.
2. **Why is it needed?** To let you generate replies right inside Gmail without opening any other tabs.
3. **How does it work?** It uses `MutationObserver` to watch the Gmail webpage. When it sees you opened a compose window, it adds the "AI Reply" button.
4. **Which files implement it?** [`manifest.json`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer%20ext/manifest.json) and [`content.js`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer%20ext/content.js).
5. **How does it interact with the rest?** Reads email text from Gmail and sends it to the Spring Boot backend.
6. **Why this approach?** It gives the smoothest possible user experience for Gmail users.

---

### H. Google Gemini AI (1.5 Flash)

1. **What is it?** Google's smart AI model.
2. **Why is it needed?** It is the brain that actually writes the email reply.
3. **How does it work?** It receives the email text and instructions, understands what the email is asking, and creates a helpful reply.
4. **Which files implement it?** Called by [`EmailGeneratorService.java`](file:///c:/Users/mdwiv/OneDrive/Desktop/Email-writer/email-writer/src/main/java/com/email/writer/app/EmailGeneratorService.java).
5. **How does it interact with the rest?** Receives prompts from our backend and sends back generated text.
6. **Why this approach?** Gemini 1.5 Flash is very fast, accurate, and free to use for developers.
