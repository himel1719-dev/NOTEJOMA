# Note Joma

NSTU EEE department er note sharing app. Student ra nijer batch er segment e note upload kore, ar teacher ra alada Teachers corner e slide ba note share kore.

## Ki ki kaj kore

- **Gmail login:** shudhu `@gmail.com` account diye login kora jay.
- **Batch segment:** Batch 16, 17, 18, 19, 20 er alada alada tab. Teacher ra **+ New batch** chepe notun batch (21, 22...) jog korte pare.
- **Note upload:** name, ID, semester, course, title, details ar Google Drive link diye note upload kora jay.
- **Teachers corner:** shudhu teacher ra upload korte pare. Baki shobai dekhte o download korte pare.
- **Search:** name, ID, course ba title diye khoja jay.
- **App hishebe install:** phone e install kore home screen theke chalano jay.

## Files

| File | Kaj |
|---|---|
| `index.html` | Pura app (design, logic, cartoon) |
| `manifest.json` | App er nam, icon, rong (install er jonno) |
| `icon-192.png`, `icon-512.png` | App icon |
| `firestore.rules` | Database er security rules |

## Dui rokom mode

**1. Demo mode (setup chhara):** `index.html` Chrome e khulun. Gmail address likhe **Continue** chapun. Data shudhu oi device e thake, onno keu dekhte pabe na. Test er jonno bhalo.

**2. Real mode (shobai ekshathe dekhbe):** Firebase setup lagbe, niche dekhun.

## Real mode setup (Firebase, free)

1. console.firebase.google.com e giye notun project banan.
2. Project e **Web app** add korun. Je `config` pabe seta `index.html` er `const config = {...}` er jaygay boshan.
3. **Authentication > Sign-in method** theke **Google** enable korun.
4. **Firestore Database** create korun. **Rules** tab e `firestore.rules` er lekha paste kore **Publish** korun.
5. Teacher der Gmail address `index.html` er `const TEACHERS = [...]` e ar `firestore.rules` er `teacher()` function e, dui jaygatei din.
6. App ta host korun (Netlify Drop ba Firebase Hosting). Je domain pabe seta **Authentication > Settings > Authorized domains** e add korun.

## Phone e install

**Chrome (Android):** host kora link khulun, **⋮ menu > Add to Home screen / Install app**.

**iPhone:** Safari te link khulun, **Share > Add to Home Screen**.

**APK:** link ta pwabuilder.com e din, **Package for stores > Android** theke APK baniye nin. Signing key file ta joto kore rakhun.

## Janar moto kichu kotha

- Notun note upload korle kon batch tab e acho seta batch hishebe jay. Rules e bhetore batch er upor check nei, tai keu onno batch e upload korte pare.
- Real mode e login kora jekono Gmail user shobar note, name ar ID dekhte pabe.
- Drive e file share korar somoy "Anyone with the link can view" set korun, noyto onno ra khulte parbe na.
- File upload hoy Drive link diye. Firebase Storage use kora hoyni.
