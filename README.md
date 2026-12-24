<div align="center">

<img src="docs/logo.png" alt="TEdu logo: the T is a desk lamp whose stem is a pencil writing in an open notebook" width="128">

# TEdu

### The teaching notebook for devoted tutors

*A complete management notebook for a solo tutor: students, classes, timetable, attendance, tuition, printable slips, test scores, lesson journals, a document library and an AI assistant. It is **one HTML file** that opens onto a live 3D teaching corner.*

**🌐 Try it now: [tedu-app.netlify.app](https://tedu-app.netlify.app)**, then click **"Xem thử bản demo"** (Try the demo). No account needed.

![Languages](https://img.shields.io/badge/languages-VI%20%C2%B7%20EN%20%C2%B7%20KO-93392C)
![Single file](https://img.shields.io/badge/entire%20app-1%20HTML%20file-B08D3F)
![WebGL2](https://img.shields.io/badge/3D-hand--written%20WebGL2-2E7BFF)
![Firebase](https://img.shields.io/badge/cloud%20sync-Firebase%20(optional)-33506B)
![License](https://img.shields.io/badge/license-MIT-2B2318)

<img src="docs/screenshots/2027-landing.jpg" alt="TEdu welcome page: a dark classroom, a spotlight on the blackboard, the headline written in chalk" width="850">

</div>

---

## Table of contents

- [Why TEdu exists](#why-tedu-exists)
- [The 2027 interface](#the-2027-interface)
- [Features](#features)
- [Screenshot gallery](#screenshot-gallery)
- [Use it in 30 seconds](#use-it-in-30-seconds)
- [Self-host your own copy](#self-host-your-own-copy)
- [Architecture & tech](#architecture--tech)
- [Security & data](#security--data)
- [Languages](#languages)
- [License](#license)

---

## Why TEdu exists

A solo tutor usually runs their classes with a paper notebook + Zalo + Excel: attendance in one place, money in another, and at the end of the month they hand-count every session before texting each parent. TEdu folds that whole routine into one page:

**Take attendance, and tuition adds itself up.** Every session you mark is billed straight into each student's monthly balance at their per-session rate. When collection day comes, open *Tuition* and every number is already there — with a printable receipt, a VietQR code pre-filled with the amount due, and ready-made parent messages.

The entire app lives in **one `index.html` file**, plus an `assets27/` folder with the baked 3D room. There is nothing to install and no server to run. Connect Firebase (optional) for Google sign-in and multi-device cloud sync.

## The 2027 interface

**The welcome page is a stage.** The room is dark and a spotlight does the talking. Scroll to a feature and the beam sweeps to that object, then the object performs its own job: the pencil ticks names in the notebook, the calendar flips to today, the tuition slip gets stamped, the score curve draws itself, the laptop answers. Everything on stage comes from the same sample notebook as the demo, so "try it" opens the exact class, student and amount you were just looking at.

| <img src="docs/screenshots/2027-attendance.jpg" alt="Spotlight on the attendance notebook" width="420"> | <img src="docs/screenshots/2027-fees.jpg" alt="Spotlight on the piggy bank and the tuition slip" width="420"> |
|:---:|:---:|

**The dashboard is a living room.** The blackboard lists today's classes, the wall calendar shows the real date, the book spines carry your class names and colours, student portraits are pinned to the cork board, and the slip next to the piggy bank shows what is still unpaid. Sun, moon and lamplight follow the real clock. Hover an object and it moves; click it and you land on the matching page.

<img src="docs/screenshots/2027-dashboard.jpg" alt="Dashboard" width="850">

The room is modelled entirely in code with Blender, its light is baked into separate layers, and a small hand-written WebGL2 renderer mixes them live, with a real shadow-casting spotlight. No 3D library. Slow devices drop resolution on their own, and a browser without WebGL2 still gets the whole app, just without the room.

**The logo is lamp, pencil and notebook.** The T is a desk lamp, its stem a pencil writing in an open notebook: everything a tutor needs for an evening of lesson planning. It flickers on when the page opens, lights up together with the desk lamp in the room, and wears a hat on holidays.

**The room dresses for the season.** The four big occasions each get a room of their own, rebuilt from scratch, and the whole app changes colour with it.

| <img src="docs/screenshots/2027-christmas.jpg" alt="Christmas: red walls, plaid curtains, a lit fireplace, candles and a tree by the snowy window" width="420"> | <img src="docs/screenshots/2027-newyear.jpg" alt="New Year's Eve: starry navy walls, a balloon arch, 2027 number balloons, a mirror ball and fireworks over the city" width="420"> |
|:---:|:---:|
| **Christmas**, 18 to 26 December | **New Year's Eve**, 27 December to 3 January |
| <img src="docs/screenshots/2027-tet.jpg" alt="Lunar New Year morning: yellow lime walls, patterned tiles, an apricot blossom tree hung with red envelopes, couplets and lanterns" width="420"> | <img src="docs/screenshots/2027-valentine.jpg" alt="Valentine: heart balloons, a teddy bear, roses and a heart-shaped hot-air balloon outside the window" width="420"> |
| **Tết (Lunar New Year)**, late January to mid February | **Valentine**, 13 and 14 February |

- **Christmas:** candles lean when you pass and relight after you blow them out, and the fireplace flares when you add a log.
- **New Year's Eve:** the mirror ball scatters light across the room, a clock counts down, and one button sets off fireworks over the city.
- **Tết:** pick a lucky bud from the apricot tree, open a red envelope for a wish, and catch the lion dance passing the window. The zodiac animal and the year's name follow the lunar calendar.
- **Valentine:** tap the balloons to release hearts, read the letter on the desk, blow out the candles.

The other dozen or so holidays (8 March, 30 April, Mid-Autumn, Teachers' Day...) use the everyday room, with walls and curtains repainted to match. Preview any of them with `?preview=`: [`noel`](https://tedu-app.netlify.app/?preview=noel), [`newyear`](https://tedu-app.netlify.app/?preview=newyear), [`tet`](https://tedu-app.netlify.app/?preview=tet), [`valentine`](https://tedu-app.netlify.app/?preview=valentine). Add `&chao` for the welcome page.

## Features

### 👩‍🏫 Classroom
- **Students** — full profiles (school, class, subject, per-session rate, parent, phone); add/edit/delete one by one or **bulk-add in an Excel-like grid** (paste straight from Excel/Google Sheets; Tab/Enter move between cells like a spreadsheet).
- **Classes with terms** — each class has start/end dates, a weekly schedule and its own colour; expired classes move themselves into an **ended-class summary** with each student's payment status.
- **Class book** — a journal per active class: enrolled students, every session taught since day one, who attended which session, and what's been collected.
- **A real calendar timetable** — week or month view with actual dates, today framed, click any cell to open that session's attendance.
- **Attendance** — per class per day: present / absent / late, session notes; past sessions can be reopened and edited.

### 💰 Finance
- **Self-calculating tuition** = sessions attended × rate; per-student, per-month tracking of collected vs. outstanding, plus a monthly progress bar.
- **Tuition slips** — serial number, every billed session, the amount written out in words, and a red **"PAID IN FULL"** stamp when settled. Print one slip or **the whole month at once**, or send parents a link they can open without an account.
- **VietQR auto-filled** with the remaining amount, or **upload your own QR image** to use permanently.
- **Ready-made parent messages** — tuition reminder, absence notice, progress report — one click to copy into Zalo/SMS.

### 📚 Learning
- **Test scores** — logged by subject/test type, a **progress chart with hover details** for every data point, auto-scaling axis.
- **Lessons & document library** — write up each session; the library accepts **every file format** (PDF, Word, Excel, images, audio, video…), stored right in the browser (IndexedDB), with previews, downloads, and attachments pinned to lessons.
- **A-to-Z guide inside the app** — 10+ chapters with interactive illustrations (a working attendance demo, a clickable sample calendar) right in the *Guide* section.

### 🤖 AI assistant
- **Command it in plain words** — *"add student Lan, class 8A, Literature, 160k"*, *"collect Minh Anh 500k"*, *"attendance for Math 9 today"*, *"delete class Văn 9"* — the assistant drafts the ledger entry for you.
- **Always confirms before writing**: every command produces a summary card (Confirm / Cancel), so a misheard name never wrecks your ledger.
- **Answers from your real data**: "what's on today?", "who hasn't paid?", "this month's total?", "show me Minh Anh" — instant answers with quick-action buttons.
- **Two modes**: a built-in offline command parser that works with zero setup, and an optional **free Gemini API key** (aistudio.google.com/app/apikey) pasted into Settings for natural conversation in any phrasing, any language.

### ☁️ Accounts & operations (with Firebase enabled)
- **Google sign-in** — the first sign-in creates the account; every teacher gets an isolated ledger, synced automatically (a "Synced / Saving" light lives in the sidebar).
- **Guest demo mode** — full sample data, click anything, nothing is written to the cloud, everything wipes itself on exit.
- **Admin page** — admins see every registered account (created date, last active, student count), can **block/unblock** accounts (enforced at the server layer), switch on **maintenance mode**, **broadcast announcements** to every user's dashboard, and appoint other admins.
- **Runs without Firebase too** — leave `TEDU_FIREBASE_CONFIG = null` and the app works offline on one device, with data in localStorage.

### 🧰 Experience
- Three languages — **Tiếng Việt · English · 한국어** — switched instantly, no reload.
- **Unsaved-work protection**: click outside a half-filled form and you get a *Keep editing / Save / Discard* dialog.
- **Every button has a tooltip** explaining what it does.
- Optimised for **iPhone/Safari** (safe areas, bottom nav), printing, and full JSON backup/restore (document library included).

## Screenshot gallery

*(Captured from the demo with sample data.)*

| | |
|:---:|:---:|
| **Student profile** — classes, month, tuition and scores in one screen<br><img src="docs/screenshots/2027-profile.jpg" width="420"> | **Timetable** — real dates, one colour per class<br><img src="docs/screenshots/2027-timetable.jpg" width="420"> |
| **Tuition** — unbilled, awaiting payment and collected at a glance<br><img src="docs/screenshots/2027-tuition.jpg" width="420"> | **Dark mode** — the lamp is on, the rest of the room rests<br><img src="docs/screenshots/2027-dark.jpg" width="420"> |

<img src="docs/screenshots/2027-mobile.jpg" alt="On a phone: welcome page, spotlight, dashboard and attendance" width="850">

## Use it in 30 seconds

1. Open **[tedu-app.netlify.app](https://tedu-app.netlify.app)**.
2. Click **"Xem thử bản demo"** (Try the demo) — you land straight in the app with 12 students, 6 classes, attendance, tuition and sample documents.
3. Like it? Go back to the sign-in screen and hit **"Sign in with Google"** — your own ledger is created instantly, empty and cloud-synced.

Or run it offline: download this repo and open [`index.html`](index.html) in a browser. For a private offline notebook, change one line to `window.TEDU_FIREBASE_CONFIG = null;`. Opened straight from disk the browser will not load the 3D room; to see it, serve the folder with `python3 -m http.server`.

## Self-host your own copy

You can stand up an independent TEdu (your own Firebase + hosting, you as admin) in **~15 minutes, 100% free**. Every step — creating the Firebase project, enabling Google Sign-In, creating Firestore, the **complete security rules**, grabbing the config, deploying to Netlify/Firebase Hosting, appointing yourself admin — is written up in:

📘 **[HUONG-DAN-TRIEN-KHAI.md](HUONG-DAN-TRIEN-KHAI.md)** *(step-by-step guide, in Vietnamese)*

The short version:

```text
1. console.firebase.google.com → Add project
2. Authentication → enable Google
3. Firestore → create DB → paste the security rules (included in the guide) → Publish
4. Project settings → create a Web app → copy firebaseConfig
5. Paste the config into index.html (the window.TEDU_FIREBASE_CONFIG = ... line)
6. Put index.html and the assets27 folder in one folder, drag that folder onto app.netlify.com/drop → instant URL
7. Authentication → Authorized domains → add that domain
8. Firestore → collection `admins` → create a doc whose ID is your email (lowercase)
```

## Architecture & tech

```text
index.html  (~1 MB, 0.4 MB over the wire: the whole app, 20 holidays, three languages)
├── HTML     welcome page + app shell (sidebar, 13 pages, sign-in gate)
├── CSS      one hand-written stylesheet, light and dark
└── JS       vanilla JavaScript — no framework, no 3D library
    ├── Data       localStorage (one key per account)
    ├── Documents  IndexedDB — binary files stay on-device, zero cloud cost
    ├── Sync       Firebase Auth (Google) + Firestore, 1.5s debounce,
    │              graceful offline fallback when config = null
    ├── Room       WebGL2: baked light layers (day, night, lamp, fireworks) mixed
    │              live, a shadow-mapped spotlight, every object animated on its own
    ├── i18n       VI/EN/KO dictionary + MutationObserver for dynamic UI
    ├── AI         offline Vietnamese command parser + optional Gemini API,
    │              every write gated behind a confirmation card
    └── Printing   pure-CSS slips, VietQR (img.vietqr.io)
assets27/   the 3D room: meshes and light maps, baked in Blender, loaded as needed
```

- **Fonts:** Google Sans Flex and Playpen Sans (Google Fonts, full Vietnamese support).
- **No build step here** — `index.html` is ready to serve. The source of the 2027 look, including the Blender scripts, lives in [tedu-fullstack/web27](https://github.com/doxuta/tedu-fullstack/tree/main/web27).
- **Updating a deployed copy** — drag the folder (`index.html` + `assets27/`) onto Netlify again. User data is untouched because it lives in Firestore.

## Security & data

- The Firebase `apiKey` inside `index.html` is a **public identifier by Firebase's design**, not a secret — real access control comes from **Firestore Security Rules** + **Authorized domains** (the full ruleset ships in the [deployment guide](HUONG-DAN-TRIEN-KHAI.md)).
- The rules guarantee: each teacher can **only read/write their own ledger**, and only while their account is `active`; users **cannot change their own** status/role; only admins (docs in the `admins` collection) can list accounts, block them, toggle maintenance, or broadcast announcements.
- An admin-blocked account is stopped at the server layer (no reads, no writes) — not just hidden buttons.
- Library files stay **on the user's device** (IndexedDB) and never upload. Regular JSON backups from *Settings* are recommended.
- The optional Gemini key is stored inside your own ledger and used only for your requests.

## Languages

The **VI / EN / 한국어** switcher sits in the sidebar and on the landing page. The interface translates instantly — including dynamic content (toasts, modals, tooltips). **Tuition receipts and parent messages intentionally stay Vietnamese**, since their audience is Vietnamese parents. With a Gemini key, the AI assistant replies in whichever language the UI is set to.

## License

Released under the [MIT](LICENSE) license — use, modify and share freely; just keep the copyright line.

---

<div align="center">

*Kept with care · TEdu, est. 2026*

Made with ☕ by **Tai Doan** — together with Claude

</div>
