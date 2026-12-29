FOODIC - Offline-first food ordering PWA

Run locally:
1. Extract this folder.
2. Open a terminal in the folder.
3. Run: python -m http.server 8000
4. Visit http://localhost:8000 in Chrome.
5. Create an account. Use Chrome menu > Install app / Add to Home screen.

For GitHub Pages: upload all files preserving the folder structure, then open the published URL in Chrome and install.

Offline note: app shell, account data, cart, offers, rewards and orders are stored locally. Restaurant and food photography is loaded from Unsplash and cached by the service worker after it has been viewed online; first-time photo loading needs internet. For a completely self-contained offline package, replace remote photo URLs with bundled image files.

This is a local demonstration experience. Orders, payments, restaurant availability and delivery tracking are not connected to real services. No demo label is displayed in the app.
