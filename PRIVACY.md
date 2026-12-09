# Privacy Policy (Template — Verify Against Source Code)

**Last Updated:** 2026  
**Project:** Quartz / UMSC  
**Maintainer:** [DEPTHER777](https://github.com/DEPTHER777)  
**Repository:** [https://github.com/DEPTHER777/umsc](https://github.com/DEPTHER777/umsc)  
**Live Website:** [https://depther777.github.io/umsc](https://depther777.github.io/umsc)

> **Important Notice for the Maintainer (`DEPTHER777`):**  
> This document is a structured privacy policy template. **Before publishing this as your final policy, you must inspect your actual source code (`Quartz.html`, `service-worker.js`, `manifest.json`, and any JavaScript files) and browser Developer Tools (Network & Application tabs) to verify every section marked `[VERIFY IN SOURCE CODE]`.** Do not leave inaccurate or unverified statements in a published privacy policy.

---

## 1. Overview

Quartz / UMSC is a browser-based music player and Progressive Web App (PWA). This privacy policy explains how user-selected files, browser storage, offline caching, and potential external requests are handled when you use the application.

## 2. User-Selected Local Music Files & Browser Permissions

- **Scoped File Selection:** Quartz / UMSC asks you to explicitly select music files through your browser's standard file picker rather than requesting unrestricted access to your entire device file system.
- **Browser Permissions:** Access to selected files is governed by your browser's permission model.
- **[VERIFY IN SOURCE CODE]:** Confirm whether any selected audio files, file metadata, or filenames are ever uploaded, transmitted, or shared with an external server or API, or whether they are processed strictly inside your browser session.

## 3. IndexedDB, Local Storage, and Playlist Persistence

- **Playlist Persistence:** User-tested behaviour on Android shows that playlists persist after closing and reopening the application.
- **Client-Side Storage:** Modern PWAs typically use browser storage mechanisms such as `IndexedDB` or `localStorage` to store playlists, preferences, or file references locally in your browser.
- **[VERIFY IN SOURCE CODE]:** Inspect `Quartz.html` and related scripts to document the exact data stored in `IndexedDB`, `localStorage`, or `sessionStorage` (e.g., playlist names, track metadata, user settings, or cached audio blobs).

## 4. PWA Caching and Offline Functionality

- **Service Worker (`service-worker.js`):** As an installable PWA, the application uses a service worker to cache core application files so it can launch without an internet connection and play locally available music offline.
- **Hosting Infrastructure:** The live website is hosted on **GitHub Pages** (`depther777.github.io`). GitHub Pages may collect standard web server logs (such as IP addresses and request metadata) according to [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## 5. External APIs, Third-Party Integrations, Lyrics, and Translation Services

- **[VERIFY IN SOURCE CODE]:** Check all `fetch()`, `XMLHttpRequest`, `<script>`, `<link>`, and API calls in the source code and browser Network tab:
  - **External APIs / CDNs:** List any third-party APIs, icon libraries, font providers (e.g., Google Fonts), or JavaScript CDNs loaded by the app, and link to their privacy policies.
  - **Lyrics or Translation Services (if applicable):** If the app integrates lyrics lookup, metadata lookup, or translation services, clearly state what data (such as song title, artist name, or lyrics text) is sent to those external services and when. If no such services are active, state that clearly after verifying.

## 6. Data Transmission

- **[VERIFY IN SOURCE CODE]:** Do not claim "no data leaves the device" unless you have verified that zero external API requests, CDN calls, lyrics/metadata lookups, or analytics scripts are executed. Document any outbound network requests here accurately.

## 7. Analytics and Tracking

- **[VERIFY IN SOURCE CODE]:** Confirm whether any analytics, telemetry, crash-reporting, or advertising scripts are included in the application.
  - If **none** are included, state that the application itself does not include third-party analytics or tracking scripts (noting GitHub Pages hosting logs separately).
  - If **any** analytics or tracking tools are present, list them and explain what data they collect.

## 8. How to Delete Your Data

Users can remove all locally stored application data at any time:

1. **Clear Browser Site Data:** Open your browser settings for `https://depther777.github.io`, and clear **Site Data**, **Cookies**, **Cache**, **Local Storage**, and **IndexedDB**.
2. **Unregister Service Worker:** In browser Developer Tools (`Application > Service Workers`), click **Unregister** if needed.
3. **Uninstall the PWA:** Remove the installed Quartz / UMSC app from your Android home screen/app settings or desktop app list.

## 9. Children's Privacy

Quartz / UMSC is a general-purpose music player and is not directed at children under 13 (or the applicable age of digital consent in your jurisdiction). **[VERIFY IN SOURCE CODE]:** Confirm that the application does not knowingly collect personal information from children.

## 10. Contact Information

If you have questions about this privacy policy or how the application handles data, please contact the maintainer via GitHub:

- **Maintainer:** `DEPTHER777`
- **Issues / Contact:** [https://github.com/DEPTHER777/umsc/issues](https://github.com/DEPTHER777/umsc/issues)
