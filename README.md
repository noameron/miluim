# Phone tracker

A shared tracker for a group of serial-numbered phones: who holds which phone, handoffs the receiver accepts, storage spots, and statuses (broken, in repair, lost). English and Hebrew.

- **Live site:** https://noameron.github.io/miluim/ (served by GitHub Pages from this branch).
- **Sign-in and data:** a Firebase project (Authentication with Google sign-in, and Cloud Firestore). Its web settings are in `config.js`. They are not secret.
- **Who can see what:** `firestore.rules`. The live copy is published in the Firebase console under **Firestore Database → Rules**, with the owner's email filled in where this copy says `OWNER_EMAIL`.
  - Admins see and manage every phone, the storage spots and the people.
  - Regular users only receive the phones they hold or that are being passed to them.
- **Passing phones:** a phone goes to a person (who taps Accept) or straight to a place such as חמ״ל or פילבוקס. Admins add places under Setup.
- **Report for chats:** admins tap **Text Message Template** on the Phones tab for a numbered checklist of every phone and where it is, ready to paste into WhatsApp.
- **Changing the app:** edit the files and push. GitHub Pages republishes the site within a minute or two.

| File | What it is |
|---|---|
| `index.html` | The app |
| `config.js` | Firebase web settings |
| `firestore.rules` | Security rules template |
| `manifest.webmanifest`, `icon-*.png` | Home-screen name and icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
