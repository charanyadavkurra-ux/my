npm# 🏋️ Beast Gym — React + Vite + Tailwind CSS

A fully responsive gym landing page inspired by the Beast Figma template.

## 📁 Project Structure

```
beast-gym/
├── src/
│   ├── components/
│   │   ├── Navbar.jsx         # Fixed nav with mobile menu
│   │   ├── Hero.jsx           # Full-screen hero section
│   │   ├── About.jsx          # About us section
│   │   ├── Facilities.jsx     # Facilities photo grid
│   │   ├── BMICalculator.jsx  # Interactive BMI tool
│   │   ├── Schedule.jsx       # Weekly class timetable
│   │   ├── Trainers.jsx       # Trainer cards (linked to detail page)
│   │   ├── Reviews.jsx        # Member testimonials
│   │   ├── Pricing.jsx        # Membership pricing plans
│   │   ├── Contact.jsx        # Contact form + info
│   │   └── Footer.jsx         # Site footer
│   ├── pages/
│   │   ├── Home.jsx           # Main page (all sections)
│   │   └── Trainer.jsx        # Trainer detail page
│   ├── App.jsx                # Router setup
│   ├── main.jsx               # Entry point
│   └── index.css              # Tailwind + custom styles
├── index.html
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
└── package.json
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ installed
- npm or yarn

### Installation

```bash
# 1. Enter project folder
cd beast-gym

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Open browser at http://localhost:5173
```

### Build for Production

```bash
npm run build
```

The output goes to the `dist/` folder — upload it to any static host.

---

## 🌐 Deployment Options

### Netlify (Recommended — Free)
1. Go to [netlify.com](https://netlify.com) → Sign up free
2. Drag & drop the `dist/` folder onto the Netlify dashboard
3. Your site is live in seconds with a free URL

### Vercel
1. Push to GitHub
2. Import repo at [vercel.com](https://vercel.com)
3. Set framework to **Vite** — deploy automatically

### GitHub Pages
```bash
npm install --save-dev gh-pages
# Add to package.json scripts: "deploy": "gh-pages -d dist"
npm run build && npm run deploy
```

---

## ✨ Features

- ✅ Fully responsive (mobile, tablet, desktop)
- ✅ React Router v6 with multi-page routing
- ✅ Trainer detail pages (/trainer/:id)
- ✅ Interactive BMI calculator
- ✅ Weekly class schedule with day filter
- ✅ Contact form with validation
- ✅ Smooth scroll navigation
- ✅ Mobile hamburger menu
- ✅ Hover animations & transitions
- ✅ Tailwind CSS utility classes
- ✅ Google Fonts (Bebas Neue + Inter)

## 🎨 Design Tokens

| Token | Value |
|-------|-------|
| Primary Black | `#111111` |
| Surface | `#1a1a1a` |
| Accent Red | `#E53E3E` |
| Red Dark | `#C53030` |
| Text White | `#ffffff` |
| Text Gray | `#9CA3AF` |

## 📝 Customization

- **Gym name/logo** → Edit `Navbar.jsx` and `Footer.jsx`
- **Hero text** → Edit `Hero.jsx`
- **Trainers** → Edit the `trainers` array in `Trainers.jsx`
- **Schedule** → Edit the `schedule` object in `Schedule.jsx`
- **Pricing** → Edit the `plans` array in `Pricing.jsx`
- **Colors** → Edit `tailwind.config.js`
- **Images** → Replace Unsplash URLs with your own images

---

Built with ❤️ using React + Vite + Tailwind CSS
