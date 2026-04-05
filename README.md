# Captanova — Premium Coaching Brand & Funnel System

A full production-ready website and conversion funnel system built with Next.js 14, TypeScript, and Tailwind CSS.

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## 📁 Project Structure

```
src/
├── app/
│   ├── (main)/              # Main site with Navbar + Footer
│   │   ├── page.tsx         # Home page
│   │   ├── about/
│   │   ├── coach/
│   │   ├── programs/
│   │   │   └── [slug]/
│   │   ├── workshops/
│   │   │   └── [slug]/
│   │   └── blog/
│   │       └── [slug]/
│   ├── funnels/
│   │   └── [slug]/          # Dynamic funnel pages (no navbar)
│   ├── checkout/
│   ├── thank-you/
│   ├── thank-you-lead/
│   └── api/
│       ├── create-order/
│       └── verify-payment/
├── components/
│   ├── Navbar.tsx
│   ├── Footer.tsx
│   ├── ProgramCard.tsx
│   ├── WorkshopCard.tsx
│   ├── BlogCard.tsx
│   ├── CTA.tsx
│   ├── Section.tsx
│   └── funnel/
│       ├── SalesFunnel.tsx
│       ├── LeadFunnel.tsx
│       └── WebinarFunnel.tsx
└── lib/
    ├── programs.ts
    ├── workshops.ts
    ├── blogs.ts
    ├── funnels.ts
    └── utils.ts
```

## 🎯 Key Routes

| Route | Description |
|-------|-------------|
| `/` | Cinematic home page |
| `/programs` | All programs listing |
| `/programs/[slug]` | Program detail + enrollment |
| `/workshops` | All workshops |
| `/workshops/[slug]` | Workshop detail + booking |
| `/blog` | Blog listing |
| `/blog/[slug]` | Blog post |
| `/about` | Brand story |
| `/coach` | Coach profile |
| `/funnels/captanova-main` | Sales funnel (no navbar) |
| `/funnels/free-masterclass` | Webinar funnel |
| `/funnels/mindset-guide` | Lead magnet funnel |
| `/checkout` | Checkout with Razorpay |
| `/thank-you` | Post-purchase page |
| `/thank-you-lead` | Post-lead page |

## 💳 Razorpay Integration

1. Sign up at [razorpay.com](https://razorpay.com)
2. Get your API keys from the dashboard
3. Add them to `.env.local`:
   ```
   RAZORPAY_KEY_ID=rzp_test_...
   RAZORPAY_KEY_SECRET=...
   NEXT_PUBLIC_RAZORPAY_KEY_ID=rzp_test_...
   ```
4. Without keys, the checkout runs in **mock mode** (auto-redirects to thank-you)

## 🎨 Design System

- **Base**: `#0D0F1A` (deep charcoal)
- **Card**: `#1A1D35`
- **Purple**: `#7C3AED`
- **Blue**: `#3B82F6`
- **Fonts**: Playfair Display (headings) + DM Sans (body)

## 🚢 Deploy to Vercel

```bash
npx vercel
```

Add your environment variables in the Vercel dashboard.
