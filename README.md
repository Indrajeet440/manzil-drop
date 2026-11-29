<div align="center">

 # 🚀 Manzil Drop — India Moves On
 
**A bold, responsive landing page for a ride-hailing platform: bikes, autos, cabs, parcels & more.**
 
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/Status-In_Development-d6f700?style=for-the-badge&labelColor=111)
 
</div>


---
 
## 📖 About
 
**Manzil Drop** is a single-page, front-end-only landing website for a fictional ride-booking service. It features a pickup/drop booking box, a service showcase, captain (driver) onboarding sections, a safety highlight, app download cards, and a full footer, all wrapped in a high-contrast black + neon-lime design.
 
No build step, no backend, no dependencies to install. Open `index.html` and it works.
 
## ✨ Features
 
- 📍 **Ride search box** with pickup & drop validation
- 🛵 **8 service cards** (Bike, Auto, Auto Share, Parcel, Cab Economy, Cab Premium, Metro Ticket, Travel), generated dynamically from a JS array
- 💬 **Custom popup modal** used across the whole site instead of ugly `alert()` boxes
- 🍔 **Slide-in side menu** (About, Safety, Careers, Blog)
- 🧑‍✈️ **Captain section** ("Flexible Hours & High Earnings") for driver signups
- 🛡️ **Safety section** with call-to-action
- 📱 **Get the App** cards for Rider & Captain apps (Play Store / App Store badges)
- 🎨 **Smooth hover animations**, sticky navbar, rounded modern UI
- 📱 **Fully responsive**, mobile-first with Tailwind utilities
## 🛠️ Tech Stack
 
| Tech | Purpose |
|------|---------|
| HTML5 | Page structure |
| [Tailwind CSS](https://tailwindcss.com/) (CDN) | Styling & responsiveness |
| Vanilla JavaScript | Popup, menu, form validation, dynamic cards |
| [Font Awesome 6](https://fontawesome.com/) | Icons |
| [Google Fonts: Montserrat](https://fonts.google.com/specimen/Montserrat) | Typography |
 
## 📁 Project Structure
 
```
manzil-drop/
├── index.html
├── README.md
└── images/
    ├── Logo.png
    ├── bike.png.png
    ├── auto.png.png
    ├── parcel.png.png
    ├── car share.png.png
    ├── auto fenace.png - Copy.png
    ├── boy.png.png
    ├── fanace.png.png
    ├── bike finace.png.png
    └── safty.png.png
```
 
> ⚠️ The `images/` folder must sit next to `index.html`, otherwise section images won't load.
 
## 🚀 Getting Started
 
### Option 1: Just open it
```bash
git clone https://github.com/<your-username>/manzil-drop.git
cd manzil-drop
# double-click index.html, or:
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```
 
### Option 2: Local server (recommended)
```bash
# Python
python -m http.server 5500
 
# or Node
npx serve .
```
Then visit **http://localhost:5500**.
 
> An internet connection is needed because Tailwind, Font Awesome, Google Fonts and the store badges load from CDNs.
 
## 🎛️ Customization
 
**Change brand color:** The neon-lime used everywhere is `#d6f700`. Search & replace it in the `<style>` block (`.rapido-yellow`, `.footer-logo-pink`).
 
**Add or edit a service:** Edit the `srv` array in the Services section:
```js
{ n: 'Bike', i: 'bike%20new.webp', m: 'Book a Bike for quick city travel!' }
// n = name, i = image file, m = popup message
```
 
**Change popup text:** Every clickable element calls `openPopup('Your message')`.
 
**Swap section images:** Replace files inside `/images` (keep the same names, or update the `src` paths in `index.html`).
 
## 🗺️ Roadmap
 
- [ ] Real maps + location autocomplete (Google Maps / Mapbox / OlaMaps API)
- [ ] Fare estimator
- [ ] Backend for booking & captain registration
- [ ] Login / OTP authentication
- [ ] Multi-language support (Hindi, English, etc.)
- [ ] Dark mode
- [ ] Actual app store links once apps are live
## ⚠️ Known Issues / Notes
 
- Service icons currently load from an external CDN (`content-cus.rapido.bike`). **Replace these with your own assets** before any public/commercial launch, since third-party hotlinking can break anytime and may raise branding/legal issues.
- Image filenames contain spaces and double extensions (e.g. `bike.png.png`). Renaming them to clean names (`bike.png`, `car-share.png`) is recommended.
- This is a **UI demo only**. Booking, payments and app features are not functional.
- Tailwind via CDN is meant for prototyping; use the Tailwind CLI/build for production.
## 🤝 Contributing
 
Contributions are welcome!
 
1. Fork the repo
2. Create your branch: `git checkout -b feature/awesome-feature`
3. Commit: `git commit -m "Add awesome feature"`
4. Push: `git push origin feature/awesome-feature`
5. Open a Pull Request
## 📄 License
 
Distributed under the MIT License. See `LICENSE` for more information.
 
## 👨‍💻 Author
 
**Indrajeet Kumar**, Application Developer
 
---
 
<div align="center">
⭐ **If you like this project, give it a star!** ⭐
 
Made with ❤️ in India · © 2026 Manzil Drop Transportation
 
</div>
