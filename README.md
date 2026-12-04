# Neha AI — private Android-friendly starter

This is a mobile-first installable-web-app starter. It is **not yet a signed native APK** and does not include a true 3D rigged avatar. The selected Cute Look is included as a static image avatar; the image pulses while browser text-to-speech is speaking.

## Run locally / on a Node hosting provider
1. Install Node.js 18+.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and set `OPENAI_API_KEY`, `SITE_PASSWORD`, and a long random `SESSION_SECRET`.
4. Run `npm start` and open the shown address.

Never commit `.env`. Put secrets only in your hosting provider's environment-variable settings. Rotate any key that has ever been pasted into chat or committed to GitHub. API use may incur separate charges.

## Android install
Deploy this app to an HTTPS host, open its URL in Chrome on Android, then use Chrome menu → Add to Home screen / Install app. A native APK/AAB needs a separate Android build/signing step.

## Privacy and limitations
- Login uses a server-side session and a single shared password; use HTTPS and a strong secret. This is a starter, not a security audit.
- Chat history is stored in the browser's local storage on that device and is not synced or encrypted at rest.
- Browser speech recognition and Hindi voice availability vary by device/browser. Natural human-quality voice needs a dedicated speech provider integration.
- The avatar is a static 2D image. True 3D facial expressions and lip-sync require a 3D model and animation/streaming provider.
- Do not use another person's photo without permission.
