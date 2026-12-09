# Security Policy

## Project Security Status

Quartz / UMSC is a community-maintained, browser-based music player and Progressive Web App (PWA). **This project has not undergone an independent professional security audit.** Users and contributors should review the code and follow standard web security best practices.

---

## How to Report a Vulnerability

If you discover a potential security issue in **Quartz / UMSC**, please report it responsibly rather than posting exploit details in public comments or social media.

### Preferred Method: GitHub Private Vulnerability Reporting
1. Go to the repository's **Security** tab on GitHub: [https://github.com/DEPTHER777/umsc/security](https://github.com/DEPTHER777/umsc/security).
2. If **Private vulnerability reporting** is enabled, click **Report a vulnerability** to submit details privately to the maintainer (`DEPTHER777`).

### If Private Vulnerability Reporting Is Not Enabled
Open a minimal GitHub issue at [https://github.com/DEPTHER777/umsc/issues](https://github.com/DEPTHER777/umsc/issues) stating that you would like to report a security concern privately, **without** including exploit steps, payloads, or sensitive details, and wait for the maintainer to provide a private contact method.

---

## What to Include in a Report

To help the maintainer understand and reproduce the issue quickly, please include:

- A clear description of the vulnerability and its potential impact.
- Affected files or features (e.g., `Quartz.html`, `service-worker.js`, `manifest.json`).
- Step-by-step instructions to reproduce the issue.
- Browser, operating system, and device details used during testing.
- Any suggested fix or mitigation, if you have one.

---

## Responsible Disclosure Expectations

- Give the maintainer a reasonable window of time to investigate, verify, and patch the issue before disclosing it publicly.
- Avoid accessing, modifying, or testing against other users' data or third-party services without authorization.
- Act in good faith to help improve the project's safety and reliability.

---

## Security Areas Worth Reviewing

When reviewing or contributing code to Quartz / UMSC, pay special attention to the following areas:

- **File Handling:** Validate selected file types safely, handle malformed audio files gracefully, and revoke temporary `Blob` / `ObjectURL` references when no longer needed to prevent memory leaks.
- **External API Requests:** If any external APIs are used, enforce `https://` endpoints, handle failed responses safely, and avoid trusting unvalidated third-party payloads.
- **URL Validation:** Validate any user-provided or dynamic URLs before navigation or loading (for example, blocking `javascript:` or unexpected schemes).
- **CORS and Cross-Origin Behaviour:** Ensure cross-origin requests and media/API headers behave predictably and do not expose unintended data.
- **Service Worker Caching (`service-worker.js`):** Cache only intended static application assets; avoid caching sensitive responses or opaque error responses, and ensure cache versioning updates cleanly.
- **IndexedDB & Browser Storage:** Store only necessary playlist/app state, handle storage exceptions cleanly, and never store secrets or sensitive credentials in `localStorage` or `IndexedDB`.
- **Third-Party Dependencies:** Audit any external scripts, fonts, or CDN-hosted libraries; pin versions and use Subresource Integrity (SRI) where appropriate.
- **API Keys and Credentials:** Never commit API keys, tokens, or private credentials to the repository or embed privileged keys inside client-side JavaScript.
- **User-Provided Input:** Sanitize or safely escape any user-supplied text (such as playlist names) and embedded file metadata (such as ID3 track titles, artists, or album names) before inserting them into the DOM (prefer `textContent` over `innerHTML` to prevent Cross-Site Scripting / XSS).
