<img src="https://raw.githubusercontent.com/arshinmrelju/Navodaya-Library/main/public/favicon.svg" align="right" width="100" alt="Navodhayam Logo" />

# Librarian Dashboard Guide 🧑‍🏫

The secure, web-based administrative panel (`admin.html`) acts as the command center for the entire Navodhayam Library System. It allows librarians to effortlessly monitor incoming user requests and manage total inventory.

## 🔐 Secure Access
Access to the dashboard is strictly gated via **Firebase Authentication**. Only authorized administrator Google/system accounts can access the real-time data endpoints. Unauthorized users are booted automatically.

---

## 🔥 Key Management Modules

### 1. The Real-Time Request Queue
No more constant page refreshing. When a member requests a book on their mobile device, the dashboard updates *instantly*. 
- **Handling Requests:** Librarians can approve a request (which marks the book as borrowed and associates it with the member's account) or reject it (putting the book back into the available inventory).

### 2. Auditory & Push Notifications 🎙️
We understand librarians are busy and might be looking away from the desk.
- **Background Keep-Alive**: The frontend uses a silent audio-loop bypass technique to prevent the browser from killing the service worker while minimized.
- **Malayalam Voice Alerts**: When a request comes in, a custom Web Speech API script announces the incoming request in priority Malayalam text-to-speech to immediately catch the librarian’s attention.

### 3. Comprehensive Analytics & Reports 📈
Quickly evaluate the health and usage stats of the library.
- Custom algorithms parse Firestore logs to generate Monthly Activity Summaries (count of total requests, borrowings, rejections).
- Use the built-in "Print Report" function to generate perfectly formatted PDF hand-outs right from the dashboard (utilizing specialized standard @print CSS media queries).

### 4. Advanced Member Actions
- Seamlessly track member's vital status (e.g., Active vs. Deceased toggle to prevent catalog misuse).
- Assign specific books to members manually from a deduplicated master inventory list.

### 5. The "Secret" 3-Tap Sync Panel
For debugging or managing sync issues out in the field without IDE access, librarians can enable a hidden UI panel. Tapping the header logo three times unlocks the manual Google Sheets Sync command center!
