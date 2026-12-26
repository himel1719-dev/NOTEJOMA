# Note Joma

A note-sharing app for the Department of EEE, NSTU. Students upload notes to their own batch's section, and teachers share slides and notes in a separate Teachers corner.

## Features

- **Gmail login:** Only `@gmail.com` accounts can sign in.
- **Batch sections:** Separate tabs for Batch 16, 17, 18, 19 and 20. Teachers can add new batches (21, 22, ...) with the **+ New batch** button.
- **Note upload:** Upload a note with your name, ID, semester, course, title, details and a Google Drive link.
- **Teachers corner:** Only teachers can upload here. Everyone else can view and download.
- **Search:** Search by name, ID, course or title.
- **Installable:** Install it on your phone and open it from the home screen like a normal app.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (design, logic and cartoons) |
| `manifest.json` | App name, icons and colors (needed for installation) |
| `icon-192.png`, `icon-512.png` | App icons |
| `firestore.rules` | Database security rules |

## Two modes

**1. Demo mode (no setup):** Open `index.html` in Chrome, enter a Gmail address and tap **Continue**. Data stays on that device only and nobody else can see it. Good for testing.

**2. Real mode (shared with everyone):** Requires a Firebase setup, described below.

## Real mode setup (Firebase, free plan)

1. Go to console.firebase.google.com and create a new project.
2. Add a **Web app** to the project. Paste the `config` you receive into `const config = {...}` in `index.html`.
3. Under **Authentication > Sign-in method**, enable **Google**.
4. Create a **Firestore Database**. In the **Rules** tab, paste the contents of `firestore.rules` and click **Publish**.
5. Add your teachers' Gmail addresses in two places: `const TEACHERS = [...]` in `index.html` and the `teacher()` function in `firestore.rules`.
6. Host the app (Netlify Drop or Firebase Hosting). Add the resulting domain under **Authentication > Settings > Authorized domains**.

## Installing on a phone

**Chrome (Android):** Open the hosted link, then tap **⋮ menu > Add to Home screen / Install app**.

**iPhone:** Open the link in Safari, then tap **Share > Add to Home Screen**.

**APK:** Enter your hosted link at pwabuilder.com and choose **Package for stores > Android** to generate an APK. Keep the signing key file safe, because you will need it for future updates.

## Good to know

- A note is uploaded to whichever batch tab is open. The security rules do not check which batch a user belongs to, so anyone can upload to any batch.
- In real mode, every signed-in Gmail user can see all notes, including names and IDs.
- When sharing a file on Drive, set access to "Anyone with the link can view", or others will not be able to open it.
- Files are shared as Drive links. Firebase Storage is not used.

## License

Released under the MIT License. See `LICENSE`.
