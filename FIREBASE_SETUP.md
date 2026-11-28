# Lifetime-Free Firebase Cloud Sync Setup ($0/month)

Nexus Commerce now syncs **users, device locks, courses, subjects, videos, Q&A, exams, live class status, and doubts** in real time across Developer, Teacher, and Student devices using **Firebase Realtime Database (Spark Plan — $0/month forever, no credit card required)**.

## 1. Create Your Free Firebase Database (2 minutes)
1. Open https://console.firebase.google.com and sign in with a Google account.
2. Click **Create a project** (or **Add project**), name it (e.g. `nexus-commerce`), and finish creation (you can disable Google Analytics).
3. In the left sidebar, click **Build → Realtime Database → Create Database**.
4. Choose a region close to your users (e.g., `asia-southeast1` or `us-central1`).
5. Choose **Start in test mode** (or set the rules below) and click **Enable**.
6. Copy the Database URL shown at the top of the Data tab (it looks like:
   `https://your-project-id-default-rtdb.firebaseio.com` or
   `https://your-project-id-default-rtdb.asia-southeast1.firebasedatabase.app`).

## 2. Connect the App
- **For testing right now (no rebuild needed):**
  Open the app → tap the **Setup Sync** pill on the Login screen (or **Cloud Sync (Firebase)** in Developer Control Center) → paste your Database URL → tap **Connect & Sync**.
- **For building APKs/apps for all students & teachers:**
  Paste the same URL into `defaultDatabaseUrl` in [firebase_config.dart](lib/config/firebase_config.dart), then build/install the app on every device. All devices will connect automatically on launch.

## 3. Recommended Rules (After Initial Testing)
Firebase test mode expires after 30 days. To keep sync working permanently on the free Spark plan, open **Realtime Database → Rules** in the Firebase Console and publish:

```json
{
  "rules": {
    "nexus_commerce": {
      ".read": true,
      ".write": true
    }
  }
}
```
