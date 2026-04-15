<img src="https://raw.githubusercontent.com/arshinmrelju/Navodaya-Library/main/public/favicon.svg" align="right" width="100" alt="Navodhayam Logo" />

# Architecture & Data Flow 📐

The Navodhayam Library System relies heavily on a serverless, event-driven architecture. This ensures low operational costs and exceptional up-time. By splitting responsibilities between native Google Sheets, Firebase, and a frontend PWA, the system scales smoothly and requires almost no backend maintenance.

---

## 🏗️ High-Level System Architecture

```mermaid
graph TD;
    Sheet[Google Sheets Master Book Inventory] -->|Apps Script Batch JSON| Firestore[(Firebase Firestore Native)];
    Firestore -->|onSnapshot Live Data Listeners| Librarian[Admin Portal JS];
    Firestore -->|onSnapshot Live Data Listeners| Member[Public Member PWA];
    Member -->|Create Request Ticket| Firestore;
    Librarian -->|Approve/Reject Ticket| Firestore;
    Librarian -->|Voice API & Push Notifications| Desktop((Admin Desktop Browser));
    Camera((Mobile Camera)) -->|Crop & Upload| Storage[(Firebase Storage)];
    Storage -->|Image URLs| Firestore;
```

---

## 📊 Data Flow Explanation

### 1. Data Ingestion (The Source of Truth)
The library's total, legacy master list exists in an organized **Google Sheet**. For non-technical library staff, this is much easier to edit natively than an SQL database. 
- A **Google Apps Script** runs an automated hook. Every time a new book is added to the sheet, it bundles the data into JSON format and injects it into **Firebase Firestore**.

### 2. The Real-Time Database Bridge
**Firestore** sits in the middle acting as the incredibly fast nervous system of the entire app. It utilizes NoSQL document-style formatting perfectly fitted for JSON objects.
- It leverages WebSockets (`onSnapshot` listeners in the frontend) so changes push to the users live, instead of forcing the web app to poll the server.

### 3. The Frontends (Event Consumers)
Our Vanilla JavaScript modules act as event listeners. 
- **The PWA (Members):** Listens to the `books` collection. If a book goes "offline", it instantly vanishes from the user search UI.
- **The Admin Repo:** Listens to the `requests` collection. When the member creates a ticket, the Database creates a new document. That triggers the Admin portal UI to generate a new Table Row, and simultaneously passes instructions to trigger the browser's Notification and Text-To-Speech APIs!
