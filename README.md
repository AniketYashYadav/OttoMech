# 🛠️ OttoMech — On-Demand Roadside Assistance Platform

> **"Your Mechanic. One Tap Away."**  
> *Because breakdowns don't wait. Verified road help in under 5 minutes.*

![OttoMech Banner](logo.jpg)

[![Live Demo](https://img.shields.io/badge/Live_Demo-Render-6D28D9?style=for-the-badge&logo=render)](https://ottomech-4s08.onrender.com)
[![PWA Ready](https://img.shields.io/badge/PWA-Offline_Ready-success?style=for-the-badge&logo=pwa)](sw.js)
[![Stack: HTML5/CSS3/JS](https://img.shields.io/badge/Stack-Vanilla_Web_Stack-blueviolet?style=for-the-badge)](styles.css)

---

## 📌 Overview

**OttoMech** is a responsive Progressive Web Application (PWA) designed to connect stranded drivers with verified nearby mechanics. Featuring a mobile-first UI inside an interactive device container, OttoMech supports dual workflows for both **Customers requesting emergency roadside aid** and **Mechanics accepting jobs and navigating to breakdown locations**.

---

## ✨ Key Features

### 🚗 Customer Experience
- 📍 **Automatic GPS Location Detection:** Uses browser Geolocation, Leaflet.js interactive maps, and cached client-side reverse geocoding to pinpoint breakdown locations.
- 🔧 **Multi-Issue Selector & Upfront Pricing:** Instant selection and automatic 18% GST calculation for Flat Tyre, Battery, Engine, Overheating, and General Repairs, with optional breakdown photo uploads.
- 👨‍🔧 **Mechanic Matching & MRI Score:** Displays verified nearby mechanics with distance, ETA, rating, and **Mechanic Reliability Index (MRI)**.
- 🗺️ **Live Navigation & Tracking:** Real-time simulated route tracking showing the assigned mechanic moving toward the customer's vehicle.
- 💳 **Simulated UPI & Cash Settlement:** Built-in UPI QR payment screen, cash settlement option, rating/tipping flow, and an instant 30-day warranty certificate generator.

### 🧰 Mechanic Partner Experience
- 📲 **Interactive Job Dashboard:** Online/offline status toggle with incoming roadside breakdown alerts showing customer distance, issue type, and estimated payout.
- 🗺️ **Job Route Navigation:** Turn-by-turn route simulation on Leaflet maps to reach customer locations quickly.
- 🛠️ **Inspection & Billing Workflow:** Multi-step progress tracker (`Drive` → `Inspect` → `Repair` → `Scan & Pay` UPI settlement).

### ⚡ Technical Highlights
- 📱 **Mobile-First Responsive Interface:** iOS/Android device frame simulation with a live status bar clock and signal indicators.
- 🌐 **PWA & Offline Mode:** Service Worker (`sw.js`) asset caching paired with an interactive **Online/Offline Mode Simulator** to test roadside connectivity loss.
- 🔒 **Client-Side Account Persistence:** Role-based registration and login (Customer vs. Independent/Garage Mechanic) managed via `localStorage`.

---

## 🏗️ Tech Stack

| Component | Technology Used |
| :--- | :--- |
| **Markup & Structure** | HTML5 (Semantic elements, Inline SVGs) |
| **Styling & Layout** | Vanilla CSS3 (Custom Variables, Flexbox, CSS Grid) |
| **Application Logic** | JavaScript (ES6+ Native DOM, State Management, `localStorage`) |
| **Interactive Maps & Geolocation** | [Leaflet.js v1.9.4](https://leafletjs.com/) (CartoDB Basemaps, Browser Geolocation API, BigDataCloud Reverse Geocoding) |
| **Typography** | Google Fonts (`Outfit`, `Plus Jakarta Sans`) |
| **PWA & Caching** | Service Worker API (`sw.js`) |

---

## 📂 Project Structure

```text
ottomech-app/
├── index.html     # Main Single-Page Application (SPA) HTML layout
├── styles.css     # Complete design system, themes, and mobile frame UI
├── app.js         # Core application state, map logic, auth & mechanics engine
├── logo.jpg       # Brand logo asset
├── sw.js          # Service worker for offline PWA caching
└── README.md      # Project documentation
```

---

## 🚀 Quick Start / Local Installation

No build steps or `npm` installations are required. Because OttoMech uses Service Workers and the Geolocation API, serve it over a local HTTP server rather than opening `index.html` directly via `file:///`.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/AniketYashYadav/ottomech-app.git](https://github.com/AniketYashYadav/ottomech-app.git)
   ```

2. **Navigate to the folder:**
   ```bash
   cd ottomech-app
   ```

3. **Launch via a local HTTP server:**
   - Open the folder in VS Code and click **Go Live** (Live Server extension), **OR**
   - Run Python's built-in server in your terminal and visit `http://localhost:8000`:
     ```bash
     python -m http.server 8000
     ```

---

## 🌐 Deployment Options

Because OttoMech is built using zero-dependency static web standards, it can be deployed on any static hosting platform in under a minute:

### Option 1: 🚀 Deploy on Render
1. Push the root project files to a GitHub repository.
2. In the Render Dashboard, click **New** → **Static Site** and connect your repository.
3. Leave **Build Command** blank, set **Publish Directory** to `.`, and click **Deploy Static Site**.

### Option 2: 🍴 Fork & Deploy on GitHub Pages
1. Fork this repository to your GitHub account.
2. Go to **Settings** → **Pages**.
3. Under **Branch**, select `main` and `/ (root)`, then click **Save**.

### Option 3: ⚡ 1-Click Deploy on Vercel or Netlify
- **Vercel:** Log in → **Add New Project** → Import this GitHub repository → Click **Deploy**.
- **Netlify:** Log in → **Add new site** → Import from GitHub → Click **Deploy site**.

---

## 📜 License

Distributed under the **BSD 3-Clause License**.

---

<p align="center">
  Crafted with ❤️ for seamless breakdown support.
</p>
