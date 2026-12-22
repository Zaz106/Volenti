![Volenti, on desktop and mobile](.github/assets/banner.jpg)

# Volenti

The website for a wellness and fitness coaching brand. Visitors can compare training packages, book a corporate workshop or join the newsletter. I designed and built it.

**[See it live](https://volenti.vercel.app)**

![The home page resizing from 1440px to 390px](.github/assets/demo.webp)

## What's in it

- **Packages:** training plans for general fitness, sport and physical jobs. Each one opens WhatsApp with the message already written.
- **Workshops:** pricing, expected return and a PDF to download.
- **Newsletter and enquiries:** branded emails to both sides, with rate limiting, validation and bot checks on the server.
- **Search and security:** page metadata, a sitemap and a strict content security policy.

## Built with

Next.js 16, React 19, TypeScript, CSS Modules, Motion and Resend. Hosted on Vercel.

## Run it

```bash
npm install
npm run dev
```

Open [localhost:3000](http://localhost:3000). The site runs without any keys. To send real emails, add these to `.env.local`:

```
RESEND_API_KEY=
FROM_EMAIL=
BUSINESS_EMAIL=
```
