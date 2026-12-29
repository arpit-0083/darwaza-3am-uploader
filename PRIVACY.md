# Privacy Policy — Darwaza 3AM Uploader

*Last updated: December 29, 2026*

## 1. Overview

**Darwaza 3AM Uploader** is a personal, private automation tool operated solely by its owner (`arpitagr0083@gmail.com`) to upload videos and review analytics for the owner's own YouTube channel. It is **not** offered as a public application or service to third-party users.

## 2. Information Accessed

When authorized by the channel owner via Google OAuth 2.0, the application requests only these YouTube API scopes:

- `https://www.googleapis.com/auth/youtube.upload` — to upload videos and thumbnails to the authorized channel.
- `https://www.googleapis.com/auth/youtube.readonly` — to read basic channel/video metadata needed for upload workflows.
- `https://www.googleapis.com/auth/yt-analytics.readonly` — to fetch video performance metrics (views, watch time, average view duration, likes, comments, shares, and subscribers gained).

## 3. How Information Is Used & Stored

- **No third-party data collection:** The application does not collect, process, sell, rent, or share personal information from any external users.
- **No external servers or tracking:** OAuth credentials (`client_secret.json` and `yt_token.json`) are stored solely in the owner's local environment and encrypted repository secrets for automated workflow execution, and are deleted at the end of each run.
- **Analytics output:** Fetched analytics metrics are printed solely for the owner's private review and are not shared externally or used for advertising.

## 4. Google API Services User Data Policy

Darwaza 3AM Uploader's use and transfer to any other app of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 5. Revoking Access & Data Deletion

The authorized Google account owner can revoke access at any time from [Google Account Permissions](https://myaccount.google.com/permissions). Revoking access immediately invalidates the stored OAuth token, and no persistent user database exists.

## 6. Contact

For questions about this privacy policy, contact: **arpitagr0083@gmail.com**.
