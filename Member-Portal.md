<img src="https://raw.githubusercontent.com/arshinmrelju/Navodaya-Library/main/public/favicon.svg" align="right" width="100" alt="Navodhayam Logo" />

# Member Portal Guide 📱

The **Navodhayam Library Member Portal** is a mobile-first, Progressive Web App (PWA) designed to provide an app-like experience directly from the mobile browser. It is optimized for low-end devices and slow connections in rural areas.

## 🌟 Core Features

### 1. Progressive Web App (PWA) Install
Users will be prompted to install the app to their device's home screen.
- Functions robustly offline by caching the core HTML, CSS, and JS bundle via Service Workers.
- Opens in a standalone window, removing the browser address bar for a seamless, immersive reading/browsing experience.

### 2. Smart Search & Content Delivery
With a catalog scaling up to 5,000+ books, showing all books at once would crash most standard mobile browsers.
- **Paginated Loading**: Books are loaded in chunks as the user scrolls.
- **Multidimensional Filters**: Members can find books quickly using Search by Title, Search by Author, or typing in the specific Book ID.
- **Glassmorphic UI**: High-end look and feel using dynamic CSS backdrop filters.

### 3. In-App Book Cover Scanning
We have integrated a custom scanning module to keep the library visually up-to-date.
- **Camera Integration**: Members and admins can snap pictures of book covers directly from the web app.
- **Image Cropping**: Ensures standard aspect ratios before hitting the databases.
- Saves straight into Firebase Storage.

### 4. Book Request Workflow
Finding a book allows the user to immediately place a "Request" or "Reserve" ticket.
1. The user selects a book and enters their Member ID.
2. The user submits the request.
3. The real-time Firestore database is instantly updated.
4. The Librarian's desktop portal chimes a voice alert notifying them of the new request!

---
> **💡 Pro-Tip for Members:** Make sure you accept the prompt to "Add to Homescreen" to ensure the fastest load times with offline caching!
