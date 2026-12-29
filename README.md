# Darwaza 3AM Uploader

**Darwaza 3AM Uploader** is a personal, single-owner desktop automation tool used solely to manage uploads and view analytics for the owner's own YouTube channel.

## Purpose & Functionality

- Uploads scheduled or manual YouTube Shorts (and custom thumbnails) via the **YouTube Data API v3**.
- Reads basic channel performance snapshots (views, watch time, likes, comments, shares, subscribers gained) via the **YouTube Analytics API**.
- Does **not** accept public sign-ups, provide services to third parties, or store other users' Google account data.

## OAuth Scopes Used

| Scope | Why It Is Needed |
| --- | --- |
| `https://www.googleapis.com/auth/youtube.upload` | Upload videos and set thumbnails on the owner's YouTube channel. |
| `https://www.googleapis.com/auth/youtube.readonly` | Verify channel/video metadata associated with uploads. |
| `https://www.googleapis.com/auth/yt-analytics.readonly` | Retrieve 7-day analytics summaries for the owner's channel. |

## Links

- **Privacy Policy:** [PRIVACY.md](PRIVACY.md)
- **Contact:** arpitagr0083@gmail.com
