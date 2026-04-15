<div align="center">
  <img src="https://raw.githubusercontent.com/arshinmrelju/Navodaya-Library/main/public/favicon.svg" width="120" height="120" alt="Navodhayam Logo">
  
  <h1>Welcome to the Navodhayam Library Wiki 📚</h1>
  <p><b>A premium, mobile-first PWA digital library system designed to empower rural communities.</b></p>
</div>

---

## 🌟 About the Project

**Navodhayam Library** is a professional, open-source digital library assistant built to modernize library management and improve borrowing experiences. Born from a mission to democratize knowledge access in rural communities, this system bridges the gap between physical book shelves and modern, real-time digital tracking.

Whether you're a library member looking to reserve your next read, or an administrator manually managing inventory and requests, Navodhayam provides an intuitive, reliable, and lightning-fast interface.

---

## 🚀 Quick Links

- [**Member Portal Guide**](Member-Portal) — Browsing, requesting, and scanning book covers.
- [**Librarian Dashboard Guide**](Librarian-Dashboard) — Managing requests, inventory, and users.
- [**Deployment & Setup**](Deployment-Guide) — How to spin up Firebase, connect Google Sheets, and host the app.
- [**Architecture & Data Flow**](Architecture) — Understanding Apps Script, Firestore, and the frontend.

---

## ✨ System Highlights

Navodhayam is split into a **Public Member Application** and a secure **Librarian Dashboard**. Both are tied together via **Firebase Firestore** for instant data synchronization.

### 📱 For Members
- **Mobile-First PWA:** Native-app-like experience. Save the site to your homescreen.
- **Glassmorphic UI:** A visually stunning design system with dark-mode support and custom animations.
- **Smart Search:** Instantly comb through 5,000+ books by ID, Author, or Title with paginated scrolling to save mobile data.
- **In-App Scanning:** Directly snap, crop, and upload book covers using device cameras.

### 🔐 For Administrators
- **Real-Time Dashboards:** Watch member requests arrive live without ever refreshing the page.
- **Voice & Push Alerts:** Automated Malayalam audio prompts and OS-level notifications inform you of new requests immediately.
- **Data Integrations:** Seamlessly ingest master book databases from Google Sheets.
- **Advanced Debugging:** Built-in hidden tools (3-tap sync) to manually pull data and test triggers on the fly.

---

## 🛠️ Technology Stack at a Glance

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | Vanilla JavaScript (ES6), HTML5, CSS3 (Custom Design Tokens) |
| **PWA & Native** | Service Workers, Web Manifests, CapacitorJS |
| **Backend & Database**| Firebase (Firestore Native, Auth, Storage, Hosting) |
| **Background Sync** | Google Apps Script (Batch uploading from Spreadsheets) |
| **APIs** | Web Speech API, Notification API |

---

## 🤝 Getting Involved

Developed by the brilliant interns of the **Department of English at Pazhassiraja College**, this project is fully open-source.

If you are a developer looking to contribute:
1. Ensure you have your `firebase-config.js` properly configured with a dev project.
2. Check the `Issues` tab for open tasks.
3. Submit a Pull Request with a clear description of your changes.

> **Note:** If you are editing the data structure, remember to check our [Firestore Security Rules](Security-Rules) page to ensure proper validation!
