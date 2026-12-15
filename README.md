# obgy-drug-guide

Personal, passcode-locked reference web app (single page, offline after first load).

The page contents are encrypted (AES-256-GCM, key derived with PBKDF2-HMAC-SHA256)
and are unreadable without the passcode. Everything the app displays ships inside
`index.html`; no external requests are made at runtime.
