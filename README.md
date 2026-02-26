# Royal Homes

A responsive, static real estate website for browsing properties and connecting with the Royal Homes brand.

---

## Overview

Royal Homes Web is a front-end website built with HTML, CSS, and JavaScript. It provides a clean, mobile-friendly experience for visitors to explore the brand, read the blog, and get in touch via the contact page.

## Features

- **Home** — Hero section, property highlights, and call-to-action
- **About Us** — Company information and brand story
- **Blog** — Articles and updates
- **Contact** — Contact form and reach-out options
- **Login** — User login entry point
- **Responsive layout** — Optimized for desktop, tablet, and mobile
- **Carousel** — Slick-based sliders for featured content
- **Sticky navigation** — Fixed navbar with collapse on small screens

## Tech Stack

| Layer      | Technology |
|-----------|------------|
| Markup    | HTML5      |
| Styling   | CSS3, Bootstrap |
| Scripting | JavaScript, jQuery |
| Icons     | Font Awesome 6 |
| Fonts     | Google Fonts (Roboto) |
| Carousel  | Slick Carousel |

## Project Structure

```
royal_homes-web/
├── index.html          # Home page
├── About-us.html       # About page
├── blog.html           # Blog page
├── Contact.html        # Contact page
├── login/
│   └── login-form.html # Login page
├── css/
│   ├── bootstrap.css   # Bootstrap framework
│   ├── style.css       # Main styles
│   └── responsive.css  # Mobile/responsive styles
├── js/
│   └── index.js        # Main scripts (tabs, carousel, navbar)
├── images/             # Logos and assets
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Optional: a local web server (e.g. [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) in VS Code) for best behavior with linked assets

### Run Locally

1. Clone or download this repository.
2. Open `index.html` in your browser, or serve the project root with a local server:

   ```bash
   # Example with Python 3
   python3 -m http.server 8000
   ```

3. Visit `http://localhost:8000` (or the path to `index.html` if opened directly).

### Without a Server

Double-click `index.html` or drag it into your browser. Some features (e.g. loading external resources) may behave differently when not served over HTTP.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is proprietary to Royal Homes. All rights reserved.

---

*Royal Homes — Your trusted partner in real estate.*
