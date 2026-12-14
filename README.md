[README.md](https://github.com/user-attachments/files/36310058/README.md)
# TES TechFest 2026 — QR Entry Pass Generator & Validator

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![No backend](https://img.shields.io/badge/Backend-None%20needed-success)

**Technical team first-year task — Task 7: QR entry passes**

A two-page tool for TES TechFest 2026: one page turns a registrations CSV into printable/shareable QR entry passes, the other validates those passes at the entry gate — by typing the ID, or scanning the QR code with a phone/laptop camera.

## 🔗 Live demo

| Page | Link |
|---|---|
| Pass generator | https://qr-generator-tes.vercel.app/ |
| Ticket validator | https://qr-generator-tes.vercel.app/validator |

Both run entirely in the browser — no server, no database, no deployment step beyond static hosting.

## ✨ What it does

### Pass generator (`index.html`)
- Drag-and-drop (or click to browse) CSV upload
- Skips blank rows and duplicate emails (case/space-insensitive), and shows a live count of valid / duplicate / incomplete rows
- Generates one pass per person: name, year, branch, and a scannable QR code
- Each ticket ID is a **deterministic SHA-256 hash** of the person's name + email — so re-running the generator on the same CSV always produces the *same* IDs, never random ones
- Download any single pass as a PNG, or all passes at once as a ZIP
- Exports a `tickets.json` file to hand off to the validator

### Ticket validator (`validator.html`)
- Loads the `tickets.json` from the generator
- **Two ways to validate:** type/paste the ticket ID, or scan the QR code live with a camera (via [jsQR](https://github.com/cozmo/jsQR))
- Instant ✅ valid / ❌ invalid result with the person's name, year and branch
- Keeps a running log of the last few scans, so gate staff can see recent check-ins at a glance

> **Note:** camera scanning requires the page to be served over HTTPS (or opened on `localhost`) — this is a browser security requirement, not a bug. The Vercel deployment above already satisfies this.

## 📄 Registrations CSV format

```
name,email,year,branch
Sample One,one@example.test,1,CSE
Aarav Sharma,aarav.sharma@college.edu,1,IT
```

Rows missing `name` or `email` are skipped automatically; repeated emails only produce one pass.

## 🧱 Tech stack

Plain HTML/CSS/JavaScript — no framework, no build step.

- [qrcodejs](https://github.com/davidshimjs/qrcodejs) — QR code rendering
- [jsQR](https://github.com/cozmo/jsQR) — camera-based QR decoding
- [JSZip](https://stuk.github.io/jszip/) — bundling all passes into one download
- Web Crypto API (`crypto.subtle.digest`) — deterministic ticket IDs, no library needed

## 📁 Repo structure

```
├── index.html               # pass generator
├── validator.html            # ticket validator
├── registrations.csv          # sample registrations list for testing
├── pass1.png                  # sample generated pass 1
├── pass2.png                  # sample generated pass 2
├── pass3.png                  # sample generated pass 3
├── screenshot_generator.png   # screenshot of pass generator UI
├── screenshot_validator.png   # screenshot of ticket validator UI
├── screenshot_camera.png      # screenshot of camera-based ticket validation
└── README.md
```

## 🖼️ Screenshots

<table>
  <tr>
    <td width="33%"><img src="pass1.png" width="100%"><p align="center"><sub>Pass 1</sub></p></td>
    <td width="33%"><img src="pass2.png" width="100%"><p align="center"><sub>Pass 2</sub></p></td>
    <td width="33%"><img src="pass3.png" width="100%"><p align="center"><sub>Pass 3</sub></p></td>
  </tr>
  <tr>
    <td colspan="3"><img src="screenshot_generator.png" width="100%"><p align="center"><sub>Entry tickets generator</sub></p></td>
  </tr>
  <tr>
    <td colspan="3"><img src="screenshot_validator.png" width="100%"><p align="center"><sub>Ticket validator</sub></p></td>
  </tr>
  <tr>
    <td colspan="3"><img src="screenshot_camera.png" width="100%"><p align="center"><sub>Ticket validator using camera</sub></p></td>
  </tr>
</table>


## ▶️ Running locally

No install needed — just open `index.html` or `validator.html` in a browser. For the camera scanner to work locally, serve the folder over `localhost` (e.g. VS Code's Live Server) rather than opening the file directly, since camera access needs a secure context.

## 🚀 Deployment

Deployed on [Vercel](https://vercel.com) directly from this repo — static files, zero config, no build command needed.
