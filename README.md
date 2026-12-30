# Rawabi Showroom

Showroom website for Rawabi Systems (Muscat, Oman): CCTV, smart home, networking and security products with services, projects and contact — built as a fast, responsive single-page site.

## Overview
Customers can browse product categories, see featured systems (ColorVu cameras, smart villa automation, access control), request a quotation and find showroom contact details in seconds.

## Features
- Hero section with core services and call-to-action
- Product categories: CCTV, Smart Home, Networking, Access Control, Intercom, POS/Odoo
- Featured products with prices in OMR and WhatsApp enquiry buttons
- Services: site survey, installation, configuration, maintenance contracts
- Projects showcase and customer trust section
- Contact section with location, hours and enquiry form

## Tech Stack
- HTML5, CSS3, Vanilla JavaScript (`index.html`, no build step)
- Deployable on GitHub Pages or any static host

## Project Structure
```
index.html   # Complete showroom website (layout, styles, product data)
README.md
```

## Getting Started
```bash
git clone https://github.com/alhusseineldaw/rawabi-showroom.git
cd rawabi-showroom
python3 -m http.server 8000   # open http://localhost:8000
```

## Customization
Edit the `PRODUCTS` array in `index.html` to change items, prices and categories. Brand colors are CSS variables at the top of the file.

## Roadmap
- Online store with cart and payment
- Arabic version with RTL layout
- Live chat and appointment booking for site surveys

## Author
Alhussein Eldaw — Rawabi Systems, Muscat, Oman
GitHub: https://github.com/alhusseineldaw
