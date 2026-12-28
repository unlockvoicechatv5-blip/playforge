# PlayForge

PlayForge is an original, mobile-friendly game discovery and creator-platform foundation. It is not affiliated with Roblox.

## Current build
- Responsive installable web app (PWA)
- Home dashboard and progress display
- Level 3 creation gate in the prototype UI
- Empty game catalog by design
- Navigation shell for Discover, Create, Avatar, Community and Profile
- Offline app-shell caching

## Implementation status
This is the frontend foundation only. Authentication, trusted XP progression, AI game generation, multiplayer, chat, moderation, avatar persistence, creator administration and GitHub project publishing are not implemented yet. The Level 3 check is a frontend demonstration, not a security boundary. These services require a secure backend.

## Publish a shareable link
In GitHub, open Settings → Pages → Build and deployment → Source and select **GitHub Actions**. After the Pages workflow is added and succeeds, the site URL will be https://unlockvoicechatv5-blip.github.io/playforge/.

## Android install
Open the published HTTPS site in Chrome and choose browser menu → **Install app** or **Add to Home screen**. This installs the PWA, not an APK. A signed APK needs a separate native packaging and release pipeline.

## Security
Keep AI keys and GitHub tokens on a server. Production needs server-side authentication, authorization, validation, rate limits, audit logs and moderation. Use least-privilege GitHub App/OAuth access for publishing games.