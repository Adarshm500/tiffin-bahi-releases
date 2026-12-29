# Delete your Tiffin Bahi account & data

**App:** Tiffin Bahi (`com.tiffinbahi.app`)  
**Developer:** Adarsh Maurya  
**Support email:** `adarshmaurya500@gmail.com`

You can request permanent deletion of your Tiffin Bahi account and cloud ledger at any time — even if you have already uninstalled the app.

## Steps to request deletion
1. **Optional backup:** If you want a copy of your records, open Tiffin Bahi → **Settings → Private backup copy save karein (JSON)** before requesting deletion.
2. **Send an email** from the **same Google email address** used to sign into Tiffin Bahi:
   - **To:** `adarshmaurya500@gmail.com`
   - **Subject:** `Tiffin Bahi Account Deletion Request`
   - **Message:** Please delete my Tiffin Bahi account and cloud ledger data.
3. **Never share** your password, OTP, or customer phone/address lists.
4. **Verification & deletion:** After confirming the request came from your registered Google account email, your Firebase Authentication account and all cloud ledger records under your account ID (`/providers/{uid}/commits/*` and `/providers/{uid}/ledger/head`) will be permanently deleted within **7 days**.
5. **Local data:** Uninstall Tiffin Bahi (or clear its app storage) on each phone to remove any local copy.

## What is deleted vs kept
- **Deleted:** Google sign-in link in Firebase Auth, all cloud ledger commits, revision head, and local journal after you clear storage/uninstall.
- **Not controlled by Tiffin Bahi:** JSON backup files you manually saved on your device and WhatsApp messages you already sent remain under your control and are not deleted automatically.
- **Retention:** No separate marketing copy of your ledger is retained after deletion completes. Minimal deletion-request confirmation emails may remain in support mail history for audit integrity.
