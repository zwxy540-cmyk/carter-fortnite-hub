# CART3R Fortnite Hub — Mobile Web App

A mobile-first, installable-style companion website. It browses public Fortnite cosmetic data from Fortnite-API.com, keeps a local gift-planning list, and links to official Epic/Fortnite pages.

## Important limitations
- Unofficial fan-made companion; not affiliated with Epic Games.
- The cosmetic catalogue is provided by a third-party public API and may be unavailable or change.
- Gift list and recipient note are stored only in this browser on this device.
- It does not verify players, access Epic account credentials, purchase items, unlock cosmetics, send gifts, or confirm delivery.
- Sign in only on official Epic websites. Do not enter Epic passwords, cookies, or tokens into this project.

## Run locally
Serve this folder over HTTPS or localhost (service workers require a secure context). For example, with Python installed:
`python -m http.server 8000`
Then open `http://localhost:8000` on the same computer.

## Put it online for iPhone
Upload the contents of this folder to a static HTTPS host such as GitHub Pages. Then open the resulting HTTPS website in Safari on iPhone:
1. Tap Share.
2. Tap Add to Home Screen.
3. Turn on Open as Web App if shown.
4. Tap Add.

See Apple's instructions: https://support.apple.com/en-ca/guide/iphone/iph42ab2f3a7/27/ios/27

This ZIP is the website source; it is not yet hosted at a public web address.
