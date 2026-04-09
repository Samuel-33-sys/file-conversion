# FileZip Pro

> Free, fast, and secure file compression & conversion — built with Next.js 14

Live demo: https://filezippro.vercel.app

---

## 🚀 Deploy to Vercel in 3 steps

### 1. Push to GitHub

```bash
# In your terminal
git init
git add .
git commit -m "Initial commit — FileZip Pro"
git branch -M main

# Create a repo on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/filezippro.git
git push -u origin main
```

### 2. Connect to Vercel

1. Go to [vercel.com](https://vercel.com) → **Add New Project**
2. Import your GitHub repository `filezippro`
3. Vercel auto-detects **Next.js** — click **Deploy**
4. Done! Your site is live in ~60 seconds.

### 3. (Optional) Custom domain

In Vercel dashboard → **Settings → Domains** → add your domain.

---

## 🛠 Local development

```bash
npm install
npm run dev
# Open http://localhost:3000
```

## 📦 Build for production

```bash
npm run build
npm start
```

---

## 🏗 Project structure

```
filezippro/
├── pages/
│   ├── _app.js          # App wrapper + global CSS
│   ├── _document.js     # HTML document + fonts
│   └── index.js         # Main homepage
├── components/
│   ├── Nav.js           # Navigation bar
│   ├── UploadZone.js    # File upload + processing UI
│   ├── Toast.js         # Notification toasts
│   └── useToast.js      # Toast state hook
├── styles/
│   └── globals.css      # All styles + animations
├── public/
│   └── favicon.svg      # App icon
├── next.config.js
├── vercel.json
└── package.json
```

---

## ✨ Features

- Drag-and-drop file upload
- Compress (PDF, images, video, audio, archives)
- Convert between 50+ formats
- iOS-style spring animations
- Scroll-triggered section reveals
- Responsive mobile-first design
- Sticky glassmorphism navbar
- Toast notifications
- Pricing tiers (Free / Pro / API)
- SEO-ready metadata
- Zero dependencies beyond Next.js

---

## 🔮 Roadmap (backend integration)

| Feature | Stack |
|---|---|
| Real compression | FFmpeg, Sharp, libvips |
| Document conversion | LibreOffice, Pandoc |
| Job queue | Redis + BullMQ |
| File storage | AWS S3 / Cloudflare R2 |
| Payments | Stripe |
| Auth | NextAuth.js |
| API | Next.js API routes |

---

## 📄 License

MIT
