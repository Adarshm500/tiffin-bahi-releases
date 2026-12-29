# Privacy Policy — Tiffin Bahi

**Effective date:** 29 December 2026  
**Operator / Developer:** Adarsh Maurya (Individual Developer)  
**Privacy & Support Contact:** `adarshmaurya500@gmail.com`  
**Android Package:** `com.tiffinbahi.app`

Tiffin Bahi helps tiffin service providers manage daily lunch/dinner deliveries, prepaid plans, one-off orders, payments, and returnable steel containers.

## 1. Information the app stores
- **Google account identity:** When you sign in via Android Credential Manager and Firebase Authentication, Tiffin Bahi receives your Google account identifier (`uid`), display name, and email address so your ledger stays tied to your own account. Tiffin Bahi never asks for your Google password or OTP.
- **Ledger data you enter:** Provider settings (optional business name, UPI ID, default tiffin rate), customer names, optional phone numbers/addresses/Maps links, meal plans, dated delivery/skip/extra/individual order history, recorded payments and corrections, returnable box history, and immutable operation metadata. Do not enter payment-card numbers or government IDs.
- **Local app storage:** Your ledger is stored locally in the app's private Android storage (`allowBackup=false`, OS cloud and device-transfer backup excluded). This is private app storage, **not** separate app-level or end-to-end encryption.
- **Cloud backup (Firebase Firestore):** For verified Google accounts, immutable ledger commits and a revision head are stored in Google Firebase project `tiffin-bahi-20261228` strictly scoped to your `uid`. No other signed-in user can read or write your ledger under the active Firestore security rules.

## 2. How your data is used
- To display your daily deliveries, balances, calendars, payment history, and steel-container counts.
- To back up confirmed records to your own Google-authenticated ledger and restore them on another supported phone signed into the same Google account.
- To generate optional local JSON backup exports when you explicitly choose **Settings → Private backup copy save karein (JSON)** using Android's file picker.

Tiffin Bahi does **not** run ads, sell customer data, or automatically transfer money between bank accounts. The app records payments you manually enter.

## 3. Third-party services & external actions
- **Google / Firebase:** Authentication (`firebase-auth`), Cloud Firestore (`firebase-firestore`), AndroidX Credentials, and Google Play Services Auth power sign-in and cloud backup. No Firebase Analytics, Crashlytics, Performance, or Google Ads SDK is directly configured in the app build. Google Play Services and Firebase may still collect operational or diagnostic data under Google's own privacy policy.
- **Voice tutorials:** Bundled Hindi audio files play offline during practice mode. If a device falls back to installed Hindi text-to-speech, that engine processes tutorial text under its provider's settings. Practice mode is isolated from real customer records and never sends messages or writes to the cloud.
- **WhatsApp, Phone & Maps links:** Opening a call, map link, or WhatsApp reminder draft happens only when you tap the action. You review reminder messages before sending them yourself.

## 4. Data portability (export)
You can save a read-only, SHA-256 checksummed JSON copy of your ledger anytime from **Settings → Private backup copy save karein (JSON)**. Exported files contain customer records — store them privately.

## 5. Retention & account deletion
Because financial entries are append-only to prevent silent tampering, individual historic commits are not overwritten in place. If you want your Tiffin Bahi account and cloud records deleted:
1. Optional: Export a private JSON backup from **Settings** first.
2. Email **`adarshmaurya500@gmail.com`** from the **same Google account email** you used in Tiffin Bahi with the subject **`Tiffin Bahi Account Deletion Request`**.
3. Never send your password, OTP, or customer records.
4. Once ownership is verified via your registered email, your cloud ledger (`/providers/{uid}/commits/*` and `/providers/{uid}/ledger/head`) and Firebase Authentication record are permanently deleted (target: within 7 days).
5. Uninstall the app (or clear app data) to remove local copies on your phones. Note: JSON files you already exported and WhatsApp messages you already sent are outside Tiffin Bahi and are not deleted automatically.

See also [ACCOUNT-DELETION-PAGE.md](ACCOUNT-DELETION-PAGE.md) for the standalone deletion request notice.

## 6. Children & contact
Tiffin Bahi is a business ledger tool for adult tiffin service providers, not directed at children.  
For privacy questions, corrections, access, export help, or deletion requests, email **`adarshmaurya500@gmail.com`**.
