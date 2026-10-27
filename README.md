# 🏰 Lucknow Property Hub (LPH)

> Premium Real Estate Services in Lucknow since 2015.

## 📌 Overview
**Lucknow Property Hub** is a premier real estate consultancy and property management agency based in Lucknow, Uttar Pradesh. Specializing in high-value residential properties, commercial leasing, land acquisitions, and real estate event management.

- **Status:** Active / Production
- **Repository:** https://github.com/kevinWebDev1/lucknow-hub
- **Theme:** Luxury Navy & Rich Gold

---

## 🎨 Brand Identity & Favicon Suite
The website is equipped with a modern multi-platform favicon suite generated from the brand's iconic architectural dome and villa crest:
- **`favicon.ico`** (Site root): Multi-resolution binary icon (16x16, 32x32, 48x48) for desktop and legacy browsers.
- **`assets/images/favicon-32x32.png` & `favicon-16x16.png`**: High-density transparent PNGs for modern browser tabs.
- **`assets/images/apple-touch-icon.png`**: 180x180 PNG tailored for iOS home screen bookmarks.
- **`assets/images/android-chrome-192x192.png` & `512x512.png`**: High-resolution icons for Android devices.
- **`site.webmanifest`**: Progressive Web App manifest with theme color `#0b1325`.

---

## 🔍 SEO & Generative Engine Optimization (GEO)
- **OpenGraph & Twitter Cards**: High-contrast social sharing previews.
- **Schema.org Structured Data**: Embedded `RealEstateAgent` JSON-LD schema with location, phone, and opening hours.
- **AI-First Manifest (`llms.txt`)**: Machine-readable context at site root for LLM search engines.

---

## 📁 Project Structure
```plaintext
lucknow-hub/
├── assets/
│   ├── images/
│   │   ├── logo.png                       # Primary brand logo
│   │   ├── mansion.png                    # Sector visual
│   │   ├── interior.png                   # Sector visual
│   │   ├── favicon-16x16.png              # Tab favicon (16px)
│   │   ├── favicon-32x32.png              # Tab favicon (32px)
│   │   ├── favicon-512x512.png            # Master crest emblem (512px)
│   │   ├── apple-touch-icon.png           # iOS home screen icon (180px)
│   │   ├── android-chrome-192x192.png     # Android launcher icon
│   │   ├── android-chrome-512x512.png     # Android splash icon
│   │   └── favicon.ico                    # Multi-res fallback
│   ├── socials/                           # Social platform icons
│   └── gallery/                           # Project photos
├── favicon.ico                            # Root multi-res ICO (16, 32, 48)
├── site.webmanifest                       # PWA manifest
├── llms.txt                               # LLM crawler manifest
├── index.html                             # Main application & metadata
├── style.css                              # Luxury gold & navy design system
├── script.js                              # Interactive animations & lightbox
└── README.md                              # Project documentation
```

---

## 🚀 Local Development
Serve the folder using any local HTTP server (such as Python, Node `serve`, or Live Server):
```bash
# Using Node.js
npx serve .

# Using Python
python -m http.server 8000
```
Open `http://localhost:8000` or `http://localhost:3000` in your web browser.
