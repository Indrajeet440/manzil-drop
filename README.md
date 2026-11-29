<div align="center">

\# 🚀 Manzil Drop — India Moves On

&#x20;

\*\*A bold, responsive landing page for a ride-hailing platform: bikes, autos, cabs, parcels \& more.\*\*

&#x20;

!\[HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)

!\[Tailwind CSS](https://img.shields.io/badge/Tailwind\_CSS-06B6D4?style=for-the-badge\&logo=tailwindcss\&logoColor=white)

!\[JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)

!\[Status](https://img.shields.io/badge/Status-In\_Development-d6f700?style=for-the-badge\&labelColor=111)

&#x20;

</div>

\---

&#x20;

\## 📖 About

&#x20;

\*\*Manzil Drop\*\* is a single-page, front-end-only landing website for a fictional ride-booking service. It features a pickup/drop booking box, a service showcase, captain (driver) onboarding sections, a safety highlight, app download cards, and a full footer, all wrapped in a high-contrast black + neon-lime design.

&#x20;

No build step, no backend, no dependencies to install. Open `index.html` and it works.

&#x20;

\## ✨ Features

&#x20;

\- 📍 \*\*Ride search box\*\* with pickup \& drop validation

\- 🛵 \*\*8 service cards\*\* (Bike, Auto, Auto Share, Parcel, Cab Economy, Cab Premium, Metro Ticket, Travel), generated dynamically from a JS array

\- 💬 \*\*Custom popup modal\*\* used across the whole site instead of ugly `alert()` boxes

\- 🍔 \*\*Slide-in side menu\*\* (About, Safety, Careers, Blog)

\- 🧑‍✈️ \*\*Captain section\*\* ("Flexible Hours \& High Earnings") for driver signups

\- 🛡️ \*\*Safety section\*\* with call-to-action

\- 📱 \*\*Get the App\*\* cards for Rider \& Captain apps (Play Store / App Store badges)

\- 🎨 \*\*Smooth hover animations\*\*, sticky navbar, rounded modern UI

\- 📱 \*\*Fully responsive\*\*, mobile-first with Tailwind utilities

\## 🛠️ Tech Stack

&#x20;

| Tech | Purpose |

|------|---------|

| HTML5 | Page structure |

| \[Tailwind CSS](https://tailwindcss.com/) (CDN) | Styling \& responsiveness |

| Vanilla JavaScript | Popup, menu, form validation, dynamic cards |

| \[Font Awesome 6](https://fontawesome.com/) | Icons |

| \[Google Fonts: Montserrat](https://fonts.google.com/specimen/Montserrat) | Typography |

&#x20;

\## 📁 Project Structure

&#x20;

```

manzil-drop/

├── index.html

├── README.md

└── images/

&#x20;   ├── Logo.png

&#x20;   ├── bike.png.png

&#x20;   ├── auto.png.png

&#x20;   ├── parcel.png.png

&#x20;   ├── car share.png.png

&#x20;   ├── auto fenace.png - Copy.png

&#x20;   ├── boy.png.png

&#x20;   ├── fanace.png.png

&#x20;   ├── bike finace.png.png

&#x20;   └── safty.png.png

```

&#x20;

> ⚠️ The `images/` folder must sit next to `index.html`, otherwise section images won't load.

&#x20;

\## 🚀 Getting Started

&#x20;

\### Option 1: Just open it

```bash

git clone https://github.com/<your-username>/manzil-drop.git

cd manzil-drop

\# double-click index.html, or:

open index.html        # macOS

start index.html       # Windows

xdg-open index.html    # Linux

```

&#x20;

\### Option 2: Local server (recommended)

```bash

\# Python

python -m http.server 5500

&#x20;

\# or Node

npx serve .

```

Then visit \*\*http://localhost:5500\*\*.

&#x20;

> An internet connection is needed because Tailwind, Font Awesome, Google Fonts and the store badges load from CDNs.

&#x20;

\## 🎛️ Customization

&#x20;

\*\*Change brand color:\*\* The neon-lime used everywhere is `#d6f700`. Search \& replace it in the `<style>` block (`.rapido-yellow`, `.footer-logo-pink`).

&#x20;

\*\*Add or edit a service:\*\* Edit the `srv` array in the Services section:

```js

{ n: 'Bike', i: 'bike%20new.webp', m: 'Book a Bike for quick city travel!' }

// n = name, i = image file, m = popup message

```

&#x20;

\*\*Change popup text:\*\* Every clickable element calls `openPopup('Your message')`.

&#x20;

\*\*Swap section images:\*\* Replace files inside `/images` (keep the same names, or update the `src` paths in `index.html`).

&#x20;

\## 🗺️ Roadmap

&#x20;

\- \[ ] Real maps + location autocomplete (Google Maps / Mapbox / OlaMaps API)

\- \[ ] Fare estimator

\- \[ ] Backend for booking \& captain registration

\- \[ ] Login / OTP authentication

\- \[ ] Multi-language support (Hindi, English, etc.)

\- \[ ] Dark mode

\- \[ ] Actual app store links once apps are live

\## ⚠️ Known Issues / Notes

&#x20;

\- Service icons currently load from an external CDN (`content-cus.rapido.bike`). \*\*Replace these with your own assets\*\* before any public/commercial launch, since third-party hotlinking can break anytime and may raise branding/legal issues.

\- Image filenames contain spaces and double extensions (e.g. `bike.png.png`). Renaming them to clean names (`bike.png`, `car-share.png`) is recommended.

\- This is a \*\*UI demo only\*\*. Booking, payments and app features are not functional.

\- Tailwind via CDN is meant for prototyping; use the Tailwind CLI/build for production.

\## 🤝 Contributing

&#x20;

Contributions are welcome!

&#x20;

1\. Fork the repo

2\. Create your branch: `git checkout -b feature/awesome-feature`

3\. Commit: `git commit -m "Add awesome feature"`

4\. Push: `git push origin feature/awesome-feature`

5\. Open a Pull Request

\## 📄 License

&#x20;

Distributed under the MIT License. See `LICENSE` for more information.

&#x20;

\## 👨‍💻 Author

&#x20;

\*\*Indrajeet Kumar\*\*, Application Developer

&#x20;

\---

&#x20;

<div align="center">

⭐ \*\*If you like this project, give it a star!\*\* ⭐

&#x20;

Made with ❤️ in India · © 2026 Manzil Drop Transportation

&#x20;

</div>

&#x20;

