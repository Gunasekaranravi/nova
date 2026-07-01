# 🚀 Nova Studio – Modern Design Agency Homepage

A premium, production-ready **Next.js 15** design agency landing page built with TypeScript, Tailwind CSS, and Framer Motion. Inspired by the aesthetic of Linear, Vercel, Framer, and Webflow.

![Nova Studio](./public/og-image.png)

---

## ✨ Features

- **Next.js 15** with App Router
- **TypeScript** – fully typed components
- **Tailwind CSS** – utility-first styling + custom design tokens
- **Framer Motion** – smooth, purposeful animations
- **Lucide React** – clean icon set
- **Responsive** – mobile, tablet, desktop
- **SEO** – Open Graph, Twitter Cards, meta tags
- **Glassmorphism** – modern glass card effects
- **Animated mesh gradients** – dynamic hero background
- **Contact form** – validation + success state (no backend needed)
- **Hamburger menu** – mobile navigation

---

## 📁 Folder Structure

```
nova-studio/
├── app/
│   ├── globals.css        # Global styles, animations, design tokens
│   ├── layout.tsx         # Root layout + SEO metadata
│   └── page.tsx           # Main page
├── components/
│   ├── Navbar.tsx         # Sticky glass navbar
│   ├── Hero.tsx           # Full-screen animated hero
│   ├── Services.tsx       # Service cards with hover glow
│   ├── Portfolio.tsx      # 6-card project grid
│   ├── Contact.tsx        # Two-column contact form
│   └── Footer.tsx         # Agency footer
├── data/
│   ├── services.ts        # Service entries
│   └── portfolio.ts       # Portfolio project entries
├── types/
│   └── index.ts           # TypeScript interfaces
├── public/
│   └── images/            # Project images
├── next.config.ts
├── tailwind.config.ts
└── README.md
```

---

## 🎨 Design System

| Token | Value |
|-------|-------|
| Primary | `#6366F1` (Indigo) |
| Accent | `#06B6D4` (Cyan) |
| Background | `#0F172A` (Slate 950) |
| Card | `#1E293B` (Slate 800) |
| Border | `rgba(255,255,255,0.08)` |
| Text | `#F8FAFC` |
| Muted Text | `#94A3B8` |
| Font | Inter (Google Fonts) |

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/nova-studio.git
cd nova-studio

# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
npm start
```

---

## ☁️ Deploy to Vercel

The easiest way to deploy is via [Vercel](https://vercel.com):

1. Push your code to GitHub
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import your repository
4. Click **Deploy** – zero configuration needed!

Or use the Vercel CLI:

```bash
npm install -g vercel
vercel
```

---

## 📦 Dependencies

| Package | Purpose |
|---------|---------|
| `next` | React framework |
| `react` + `react-dom` | UI library |
| `typescript` | Type safety |
| `tailwindcss` | Utility-first CSS |
| `framer-motion` | Animations |
| `lucide-react` | Icons |

---

## 🛠️ Customization

### Change Agency Name
Update `Nova Studio` references in:
- `components/Navbar.tsx`
- `components/Footer.tsx`
- `app/layout.tsx` (metadata)

### Update Services
Edit `data/services.ts` to modify service cards.

### Update Portfolio Projects
Edit `data/portfolio.ts` to modify portfolio entries.

### Update Contact Info
Edit `components/Contact.tsx` – `contactInfo` array.

---

## 📄 License

MIT License – free to use for personal and commercial projects.

---

Made with ❤️ by Nova Studio
