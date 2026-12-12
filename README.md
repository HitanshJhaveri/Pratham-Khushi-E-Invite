# PRATHAM & KHUSHI — Digital Wedding Invitation

**Dates:** 26th & 27th February 2027  
**Venue:** Sterling Ooty Fern Hill, Ooty  
**Hashtag:** `#PrathamKiKhushi`

---

## Folder Structure

```text
PRATHAM_and_KHUSHI_Wedding_Invitation/
├── README.md                              # Setup, preview & hosting guide
├── kp_wedding_invite_standalone.html      # Single-file version (all images + song embedded)
└── web/                                   # Fast-loading folder ready for live web hosting
    ├── index.html                         # Main invitation page
    └── assets/                            # Optimized artwork, sprites & Aaj Sajeya MP3
        ├── cover_seal.jpg
        ├── kp_crest_logo.png
        ├── slide_00_hillside.jpg
        ├── slide_02_pastel_sky.jpg
        ├── slide_04_carnival.jpg
        ├── carnival_balloon.png
        ├── slide_06_sangeet_2.jpg
        ├── slide_03_myara.jpg
        ├── myra_lotus_bud.png
        ├── slide_07_baraat.jpg
        ├── slide_08_varmala.jpg
        ├── slide_08_wedding.jpg
        ├── slide_09_rsvp.jpg
        └── aaj_sajeya.mp3
```

---

## Quick Preview (Offline)

Double-click **`kp_wedding_invite_standalone.html`** to open the complete invitation in Chrome, Safari, or Edge. All images and the *Aaj Sajeya* soundtrack are embedded inside that single file.

---

## Publishing Online (for WhatsApp Sharing)

Upload the contents of the **`web/`** folder (not the standalone file—`web/` loads much faster on mobile networks):

- **Netlify Drop (fastest):** Go to [app.netlify.com/drop](https://app.netlify.com/drop) and drag-and-drop the `web/` folder to get an instant HTTPS link.
- **GitHub Pages:** Push the contents of `web/` to the root of a repository and enable Pages in **Settings → Pages → Deploy from branch**.
- **Vercel / Cloudflare Pages:** Connect your repo or upload `web/` directly as a static site (no build step required).

---

## Slides & Interactive Features

1. **Wax-Seal Gate Cover:** Sideways center-split opening with *Click to open* prompt.
2. **Slide 1 — Opening Hillside:** 3-second KP botanical crest + `#PrathamKiKhushi` reveal, transitioning to couple details, with looping pastel butterflies fluttering across the greenery and *Aaj Sajeya* playing continuously (1-second fade-out / 1-second fade-in loop).
3. **Slide 2 — Formal Invitation:** Sacred invocations, Ambavat Family invitation, and PRATHAM & KHUSHI family lineage.
4. **Slide 3 — The Grand Gala (Carnival):** Drifting upper hot air balloon, rising lower hot air balloon, and falling golden stars.
5. **Slide 4 — The Melody of Love (Sangeet):** Subtle dim-in / dim-out lantern glow and rising champagne-gold stardust.
6. **Slide 5 — The Mama's Blessing (Myra):** Five hanging real-watercolor lotuses smoothly opening wide, holding open, and closing.
7. **Slide 6 — Band Baaja Baarat:** Pastel-pink and bougainvillea petal shower.
8. **Slide 7 — The Eternal Exchange (Varmala) & Samdhi Milan:** Matching floral petal shower.
9. **Slide 8 — 7 Vachan (Phera):** Matching floral petal shower with Chovihar dinner details.
10. **Slide 9 — RSVP (Sterling Ooty Fern Hill):** Interactive guest name confirmation, downloadable `.ics` calendar invite (*Save to Calendar*), and direct Google Maps link (*Get Location*).

---

## Easy Customizations

- **Swap the music:** Replace `web/assets/aaj_sajeya.mp3` with any MP3 using the same filename.
- **Edit text, timings, or venue link:** Open `web/index.html` in any code editor (VS Code, Notepad++, etc.) and update the text directly.
- **Collect RSVPs in a shared spreadsheet:** Currently, `Confirm RSVP` saves locally in the visitor's browser (`localStorage`). To log responses centrally across all guests, point `handleConfirmRsvp()` in `web/index.html` to a Google Apps Script Web App URL or Formspree endpoint.
