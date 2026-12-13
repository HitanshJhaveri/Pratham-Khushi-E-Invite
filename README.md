# Pratham & Khushi — Digital Wedding Invitation (`#PrathamKiKhushi`)

Interactive, mobile-first (`9:16`) digital wedding invitation for **Pratham & Khushi** (26th & 27th February 2027 at **Sterling Ooty Fern Hill, Ooty**). Built with zero framework dependencies so it loads fast and plays smoothly on iOS Safari, Android Chrome, Samsung Internet, and WhatsApp/Instagram in-app browsers.

---

## Project Structure (A–Z)

```text
pratham-and-khushi-wedding-invite/
├── index.html                        # Production modular entry point (recommended for Vercel/Netlify/GitHub Pages)
├── standalone.html                   # Single-file self-contained version (all images + audio embedded)
├── css/
│   └── styles.css                    # Full responsive, GPU-composited mobile-first stylesheet
├── js/
│   └── main.js                       # Gate animation, audio fade/loop, touch-safe auto-scroll, RSVP logic
├── assets/
│   ├── images/
│   │   ├── gate-cover.jpg            # Wax-seal double-door opening cover
│   │   ├── monogram-kp-crest.png     # Botanical KP wedding crest (Slide 1 intro)
│   │   ├── slide-01-hero-hillside.jpg
│   │   ├── slide-02-formal-hills.jpg
│   │   ├── slide-03-carnival.jpg
│   │   ├── carnival-balloon.png      # Floating hot-air balloon overlay (Slide 3)
│   │   ├── slide-04-sangeet.jpg
│   │   ├── slide-05-myra.jpg
│   │   ├── myra-lotus-petal.png      # Animated hanging lotus petal layer (Slide 5)
│   │   ├── slide-06-baraat.jpg
│   │   ├── slide-07-varmala.jpg
│   │   ├── slide-08-phera.jpg
│   │   ├── slide-09-rsvp-resort.jpg
│   │   └── og-preview.jpg            # 1200x630 preview card for WhatsApp / iMessage sharing
│   ├── icons/
│   │   ├── favicon.png               # Browser tab icon (64x64)
│   │   ├── apple-touch-icon.png      # iOS home screen icon (180x180)
│   │   └── icon-512.png              # Web manifest icon (512x512)
│   └── audio/
│       └── wedding-soundtrack.mp3    # Background wedding music
├── manifest.webmanifest              # Mobile PWA metadata
├── vercel.json                       # Vercel caching & clean URL rewrite config
├── netlify.toml                      # Netlify caching & redirect config
├── _redirects                        # Netlify fallback redirects
├── .gitignore                        # Standard Git ignore rules
└── README.md                         # This guide
```

---

## Mobile Glitch Fixes Included

- **No iOS Safari keyboard auto-zoom:** RSVP input uses `16px` font size and native appearance reset so tapping the input never zooms the viewport.
- **No virtual-keyboard layout squish:** Frame height syncing ignores sudden height drops while the RSVP input is focused, keeping all 9 slides stable while typing.
- **Notch & home-bar safe:** Uses `viewport-fit=cover`, `100svh`/`100dvh`, and `env(safe-area-inset-*)` padding on the top-right mute button and bottom scroll badge.
- **60fps GPU rendering on all phones:** Removed heavy `filter: blur()` repaints on text reveals, added `backface-visibility: hidden` on the split gate panels to eliminate iOS white flashes, and added `contain: layout style paint` on each slide.
- **Touch momentum harmony:** Auto-scroll waits until inertial finger-flick scrolling settles before resuming, preventing scroll tug-of-war on iPhone and Android.
- **Reliable mobile audio:** Removed the conflicting `loop` attribute so the smooth 1-second fade-in repeat works properly, and unified `visibilitychange` + `pagehide` handlers so audio pauses cleanly when switching tabs or closing WhatsApp's in-app browser.
- **Compact phone text guards:** Responsive font clamps for `<= 365px` narrow screens and `<= 670px` short screens (e.g., iPhone SE, small Androids) prevent horizontal clipping.
- **Deduplicated assets:** Shared assets (`gate-cover.jpg`, `carnival-balloon.png`, `myra-lotus-petal.png`) are stored once instead of duplicated inline, speeding up load times on mobile networks.

---

## Local Preview

Because browsers restrict certain features on `file://` URLs, preview `index.html` with any local static server:

```bash
# Option 1: Python 3
python3 -m http.server 8080

# Option 2: Node.js
npx serve .
```

Then open `http://localhost:8080` (or open `standalone.html` directly if you want a quick single-file preview without a server).

---

## Deployment

### Vercel (Recommended)
1. Push this folder to a GitHub repository (or run `npx vercel` inside the folder).
2. `vercel.json` automatically enables clean URLs and long-term caching for `/assets/*`.
3. Update the `og:image` meta tag in `index.html` to your full live URL (for example, `https://pratham-and-khushi.vercel.app/assets/images/og-preview.jpg`) so WhatsApp displays the wax-seal thumbnail when you share the link.

### Netlify
Drag and drop the entire folder into [Netlify Drop](https://app.netlify.com/drop) or connect your Git repo. `netlify.toml` and `_redirects` are already configured.

### GitHub Pages
Push to a repository and enable **Settings → Pages → Deploy from a branch (`main` / root)**.

---

## Customizing Content

- **Names, dates, timings & venue text:** Edit `index.html` directly (all copy is live HTML text).
- **Colors, typography & slide spacing:** Edit CSS custom properties at the top of `css/styles.css`.
- **Auto-scroll speed or timings:** Adjust `AUTO_SCROLL_PX_PER_SEC` and `AUTO_RESUME_DELAY_MS` at the top of `js/main.js`.
- **Artwork or music:** Replace any file inside `assets/images/` or `assets/audio/` keeping the same filename.
