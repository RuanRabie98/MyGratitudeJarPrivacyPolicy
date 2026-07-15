# Privacy Policy — My Gratitude Jar

**Last updated:** July 15, 2026  
**Effective date:** March 4, 2026

My Gratitude Jar ("the App", "we", "us", or "our") is a personal gratitude journaling application for Android developed by an independent developer. This Privacy Policy explains how we collect, use, store, and protect your information when you use the App.

By installing or using the App you agree to this Privacy Policy. If you do not agree, please uninstall the App and discontinue use.

---

## 1. Information We Collect

### 1.1 Information You Provide

| Data | Description |
|---|---|
| **Gratitude entries** | Text you write, mood selections, and the date of each entry |
| **Photos** | Images you optionally attach to entries (compressed and stored as JPEG) |
| **Voice memos (optional)** | Audio recordings you attach to entries (up to 15 seconds), plus optional transcript text and confidence score |
| **Display name** | A name you choose to personalise the App |
| **Memory capsules** | Titles and personal messages you write when sealing a memory capsule |
| **Bug reports** | Title, description, and device information you submit through the in-app bug report form |
| **Liked quotes** | Daily quotes you mark as favourites |

### 1.2 Information Collected Automatically

| Data | Description |
|---|---|
| **Firebase User ID** | A unique, anonymous identifier assigned when you first open the App |
| **Analytics events** | Non-personal usage events such as app opens, entry counts, feature interactions (e.g. jar shaken, affirmation completed), mood check-in values (e.g. "grateful", "anxious"), and time-of-day window (morning/afternoon/evening). No gratitude entry text is included. |
| **AI usage counters** | A daily count of AI/voice feature uses (prompts generated, suggestions requested, voice memo quota checks) stored per user ID to enforce rate limits. No gratitude entry text is stored in these counters. |
| **Crash & error reports** | Stack traces, device model, OS version, and app state at the time of a crash or error |
| **Device information** | Browser/device user-agent string (collected only when you submit a bug report) |
| **Subscription status** | Your subscription tier (free or premium) as managed by Google Play |

### 1.3 Information from Third-Party Sign-In

If you choose to sign in with **Google** or **email/password**, we receive:

- Your email address
- Your display name (Google sign-in only)
- Your profile photo URL (Google sign-in only)

Signing in is **optional**. You can use the App fully without creating an account (anonymous mode).

---

## 2. How We Use Your Information

We use the information we collect to:

- **Provide core functionality** — store, display, and organise your gratitude entries, streaks, and memory capsules
- **Capture voice entries** — store and play optional voice memo recordings linked to gratitude entries
- **Sync your data** — if you sign in, we sync your entries, streaks, profile, and liked quotes to the cloud so you can access them across devices
- **Improve the App** — anonymous usage analytics help us understand which features are used and identify areas for improvement
- **Fix bugs and crashes** — crash reports help us diagnose and resolve technical issues
- **Send reminders** — deliver local notifications at your chosen time (never push marketing messages)
- **Process subscriptions** — manage your premium subscription through Google Play
- **Generate personalised prompts** — for premium users, your selected mood and the current time of day are sent to Google's Gemini API (server-side) to generate a tailored daily journaling prompt. No gratitude entry text is ever sent to the AI service.
- **Generate entry suggestions** — if you use the AI suggestion feature, the short mood description you type (up to 500 characters) is sent to Google's Gemini API to generate example gratitude entries.
- **Transcribe voice memos** — if you choose voice memos, audio may be sent to Google Cloud Speech-to-Text to generate transcript text shown in-app.

We **never** use your gratitude entry text or photos for advertising, marketing, profiling, or training AI/ML models. Mood data is sent to the Gemini API solely to generate prompts and suggestions on your behalf; we do not control Google's data use of API inputs — see [Google's Generative AI Terms](https://policies.google.com/privacy) for details.

---

## 3. Data Storage & Security

### 3.1 Local Storage (On-Device)

All your data is stored locally on your device first. The App works fully offline. Local data includes entries, streaks, capsules, preferences, and cached content.

### 3.2 Cloud Storage (Firebase)

If you are signed in (including anonymously), the following data is synced to cloud services:

- Gratitude entries (text, mood, dates, and optional voice transcript fields)
- Voice memo file metadata (for example storage path and download URL)
- Streaks
- User profile (display name, preferences)
- Liked quotes
- Bug reports
- AI usage counters (daily count of AI feature calls per user, stored at `users/{your_id}/aiUsage/{date}`)

Voice memo audio files are stored in Firebase Cloud Storage under user-scoped paths (for example `users/{your_id}/voice-memos/{entry_id}.{ext}`).

Data is stored under your unique user ID at paths such as `users/{your_id}/...` in Firestore and Firebase Cloud Storage.

Cloud data is protected by Firebase Security Rules that restrict access to your own data only. Data is encrypted in transit (TLS) and at rest by Google Cloud.

### 3.3 Data Residency

Our Firebase project and Cloud Functions are hosted in the United States (us-central1). Your data may be processed and stored in the United States.

---

## 4. Third-Party Services

The App uses the following third-party services, each with their own privacy policies:

| Service | Provider | Purpose | Privacy Policy |
|---|---|---|---|
| **Firebase Authentication** | Google | User sign-in & identity | [Firebase Privacy](https://firebase.google.com/support/privacy) |
| **Cloud Firestore** | Google | Cloud database for data sync | [Firebase Privacy](https://firebase.google.com/support/privacy) |
| **Firebase Cloud Storage** | Google | Cloud storage for uploaded voice memo audio files | [Firebase Privacy](https://firebase.google.com/support/privacy) |
| **Firebase Analytics** | Google | Anonymous usage analytics | [Firebase Privacy](https://firebase.google.com/support/privacy) |
| **Firebase Crashlytics** | Google | Crash & error reporting | [Firebase Privacy](https://firebase.google.com/support/privacy) |
| **Google Play Billing** | Google | Subscription payments | [Google Privacy Policy](https://policies.google.com/privacy) |
| **RevenueCat** | RevenueCat Inc. | Subscription management | [RevenueCat Privacy](https://www.revenuecat.com/privacy/) |
| **Google Gemini API** | Google | AI-generated daily prompts and entry suggestions (premium feature) — receives your selected mood and time of day, or a short mood description you type | [Google Privacy Policy](https://policies.google.com/privacy) |
| **Google Cloud Speech-to-Text** | Google | Voice memo transcription (optional, user-initiated) | [Google Privacy Policy](https://policies.google.com/privacy) |
| **Open-Meteo** | Open-Meteo | Weather data for the home screen — receives your approximate GPS coordinates to fetch local weather conditions | [Open-Meteo Privacy](https://open-meteo.com/en/terms) |

We do not sell, rent, or share your personal data with any third parties for advertising or marketing purposes.

---

## 5. Permissions

The App requests the following Android permissions:

| Permission | Why It's Needed |
|---|---|
| **Internet** | Connect to Firebase, Google Play, and the weather and AI services |
| **Camera** | Take photos to attach to gratitude entries (only when you choose to) |
| **Photo/media access** | Select photos from your gallery to attach to entries |
| **Microphone & audio settings** | Optional voice memo recording and optional speech recognition/transcription features (only when you choose to) |
| **Notifications** | Send your daily gratitude reminder at your chosen time |
| **Boot completed** | Restore your reminder alarm after a device restart |
| **Location (coarse & fine)** | Fetch local weather conditions for the home screen weather widget. Location is sent directly to Open-Meteo and is never stored on our servers. |
| **Billing** | Process in-app subscriptions through Google Play |

All permissions are requested at the time of use — the App does not access your camera, microphone, or photos unless you initiate the relevant feature.

---

## 6. Data Retention

- **Your data is retained as long as your account exists.** We do not automatically delete your entries or profile data.
- **Crash reports and analytics** are retained according to Firebase's standard retention periods (typically 90 days for Crashlytics, 14 months for Analytics).
- **Bug reports** are retained in Firestore until manually deleted by the developer.

---

## 7. Your Rights & Choices

### 7.1 Access & Control

- **View your data**: All your entries, streaks, and profile data are visible within the App at any time.
- **Delete individual entries**: You can delete any gratitude entry from within the App. Deleted entries are removed from both local storage and the cloud.
- **Sign out**: You can sign out at any time from Settings. Signing out disconnects cloud sync.
- **Disable analytics**: You can disable Firebase Analytics through your device's Google settings (Ads → Opt out of Ads Personalization).
- **Disable reminders**: You can turn off daily reminders in Settings at any time.

### 7.2 Account Deletion

To request complete deletion of your account and all associated data, please contact us at the email address listed below. We will delete your Firestore data, Firebase Storage media files, authentication record, and any bug reports within 30 days of your request.

---

## 8. Children's Privacy

The App is **not directed at children under the age of 13**. We do not knowingly collect personal information from children under 13. If you are a parent or guardian and believe your child has provided us with personal data, please contact us so we can delete it.

---

## 9. Changes to This Policy

We may update this Privacy Policy from time to time. When we do, we will update the "Last updated" date at the top of this page. We encourage you to review this policy periodically. Continued use of the App after changes constitutes acceptance of the updated policy.

---

## 10. Contact Us

If you have any questions, concerns, or requests regarding this Privacy Policy or your data, please contact us at:

**Email:** devyprabs@gmail.com

---

*This privacy policy applies to the My Gratitude Jar Android application (package: com.mygratitudejar.app) distributed on Google Play.*
