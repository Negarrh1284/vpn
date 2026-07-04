# VPN Landing Page 🛡️

A clean, responsive landing page for a VPN service, built with HTML and Tailwind CSS v4. The page is in Persian (Farsi) with full RTL layout support.

---

## ✨ Features

- Fully responsive design (mobile, tablet, desktop)
- RTL (Right-to-Left) layout for Persian language
- Built with Tailwind CSS v4 utility classes
- Sections included:
  - Navbar with mobile hamburger menu
  - Hero section with stats (users, locations, servers)
  - Features / highlights section
  - Pricing plans (Free, Standard, Premium)
  - Customer testimonials slider
  - Newsletter subscription banner
  - Footer with links and social media icons

---

## 🗂️ Project Structure

```
vpn-landing-page/
├── index.html
├── package.json
├── package-lock.json
├── css/
│   └── style.css          # Custom styles & CSS variables
├── src/
│   └── output.css         # Tailwind compiled output
└── assets/
    ├── icons/             # SVG icons (logo, menu, user, location, etc.)
    └── images/            # Images (hero, pricing boxes, customer avatars)
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- npm

### Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/vpn-landing-page.git
cd vpn-landing-page
```

2. Install dependencies:

```bash
npm install
```

### Running Tailwind CSS

To watch for changes and compile Tailwind CSS:

```bash
npx @tailwindcss/cli -i ./css/style.css -o ./src/output.css --watch
```

To build once for production:

```bash
npx @tailwindcss/cli -i ./css/style.css -o ./src/output.css --minify
```

### View the Page

Simply open `index.html` in your browser after building the CSS:

```bash
open index.html
```

Or use a live server extension (e.g., **Live Server** in VS Code) for a better development experience.

---

## 🛠️ Built With

| Technology | Version |
|---|---|
| HTML5 | - |
| Tailwind CSS | v4.x |
| @tailwindcss/cli | v4.x |

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request
