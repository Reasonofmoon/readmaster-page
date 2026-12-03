<a id="readme-top"></a>

<div align="center">

# ReadMaster — Parent Briefing Page

**Landing page for the ReadMaster English library parent briefing at the Okgil-dong (Bucheon) campus, with grade-level writing samples to download, a printable curriculum guide and a reservation form.**

![Static](https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-blue)
![Netlify](https://img.shields.io/badge/deploy-Netlify-00C7B7?logo=netlify&logoColor=white)

**English** · [한국어](./README.ko.md)

</div>

---

## 📄 What's inside

| File | Purpose |
|---|---|
| `index.html` | Briefing page: reading-intervention system, goals by grade band, Academy OS, briefing details, reservation form |
| `readmaster-curriculum-guide-A4.html` / `.pdf` | Curriculum guide laid out for A4 printing |
| `downloads/` | Writing samples from grade 2–3 through high school year 3 (1 PDF, 9 DOCX) |
| `assets/` | Hero background and logo |
| `DESIGN.md` | Color, type and layout rules for the page |
| `netlify.toml` | Publishes the repo root with security headers |

## 📝 Reservation form

On submit, the form saves each entry to `localStorage` (`readmaster-reservations`) as a backup, then posts it to a Google Apps Script web app set in `GAS_ENDPOINT` inside `index.html`.

> [!IMPORTANT]
> If you deploy this page for a different event, change `GAS_ENDPOINT` to your own Apps Script URL. Otherwise reservations go to the original sheet.

## 🚀 Run locally

```bash
git clone https://github.com/Reasonofmoon/readmaster-page.git
cd readmaster-page
python -m http.server 8080   # → http://localhost:8080
```

<div align="center">

<a href="#readme-top">⬆ Back to top</a>

</div>
