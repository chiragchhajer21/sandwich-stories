# 🥪 Sandwich Stories

A beautiful Next.js café website with Tailwind CSS, Framer Motion animations, and TypeScript.

## Setup Instructions

### Step 1: Create Next.js project

```bash
npx create-next-app@latest sandwich-stories --typescript --tailwind --app --no-src-dir
cd sandwich-stories
npm install framer-motion lucide-react clsx tailwind-merge
```

### Step 2: Copy files from this zip

Copy all files from this zip into your project folder, replacing any existing files.

### Step 3: Run the project

```bash
npm run dev
```

Open http://localhost:3000

## Folder Structure

```
sandwich-stories/
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   ├── page.tsx
│   ├── not-found.tsx
│   ├── menu/page.tsx
│   ├── about/page.tsx
│   ├── gallery/page.tsx
│   └── contact/page.tsx
├── components/
│   ├── layout/
│   │   ├── Navbar.tsx
│   │   └── Footer.tsx
│   ├── sections/
│   │   ├── Hero.tsx
│   │   ├── FeaturedMenu.tsx
│   │   ├── WhyChooseUs.tsx
│   │   ├── Testimonials.tsx
│   │   ├── GalleryPreview.tsx
│   │   └── ContactCTA.tsx
│   ├── WhatsAppButton.tsx
│   └── ContactForm.tsx
├── data/
│   ├── menu.ts
│   ├── gallery.ts
│   └── testimonials.ts
├── types/
│   └── index.ts
├── utils/
│   └── cn.ts
├── tailwind.config.ts
└── next.config.ts
```

## Pages

- **Home** `/` - Hero, Featured Menu, Why Choose Us, Testimonials, Gallery Preview, CTA
- **Menu** `/menu` - Full menu with search & category filters
- **About** `/about` - Story, values, stats
- **Gallery** `/gallery` - Photo gallery with category filter
- **Contact** `/contact` - Contact form + map + info
