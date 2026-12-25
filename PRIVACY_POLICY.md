# Privacy Policy

**Last updated:** December 25, 2026

## 1. Overview
**Auto News Video** ("the Application") respects your privacy. This Privacy Policy explains how the Application handles data when you authenticate and upload videos via third-party APIs such as TikTok and YouTube.

## 2. Information We Process
When you authorize the Application via OAuth 2.0, the Application temporarily processes:
- **OAuth Tokens:** Access tokens and refresh tokens required solely to upload videos or drafts to your connected account.
- **Account Identifiers:** Basic profile identifiers (`user.info.basic`) needed to complete the OAuth handshake.
- **Media Content:** Video files, titles, and captions that you choose to generate and upload.

## 3. How Data Is Stored & Used
- All OAuth tokens and generated video files are stored locally on your own machine or private server (`.env.local` and `output/`).
- The Application does **not** sell, rent, or share your personal data or OAuth tokens with any third party, other than sending your authorized upload requests directly to the official TikTok or YouTube APIs.

## 4. Data Retention & Revocation
- You can revoke the Application's access at any time from your TikTok or Google account security settings, and delete local tokens from `.env.local`.

## 5. Contact
For privacy-related inquiries or data deletion requests, please contact the repository owner via GitHub.
