# SMART TAP — Digital Solutions for Business

SMART TAP is a digital development studio based in Tashkent, Uzbekistan, founded by **Каримов Иззатулло (Karimov Izzatullo)**.

Official website: https://smarttap.uz/  
Founder profile: https://smarttap.uz/founder/

## What SMART TAP builds

- Custom business and corporate websites
- Online catalogs and e-commerce stores
- Digital showcases and ordering flows for jewelry brands
- Websites and customer journeys for gold-buying businesses
- Telegram bots and Telegram Mini Apps
- Admin panels and customer accounts
- Business process automation
- POS, CRM and third-party API integrations
- QR and NFC customer experiences

The approach is project-specific: understand the business and customer journey first, then design the structure, visual language, features and integrations. SMART TAP aims to deliver useful digital products rather than repeat one generic template.

## Selected projects

- Flora Shop — https://flora.smarttap.uz/
- Feruza Flowers — https://feruza.smarttap.uz/
- Fotimaxon Diamond — https://fotimaxon-diamond.onrender.com/
- MYGOLD.UZ website — https://mygold-landing.onrender.com/
- MyGold Telegram bot — request a demo via https://t.me/SmartTap_uz

## Platform implementation

This repository contains the SMART TAP website and digital business profile platform.

- Express API and PostgreSQL schema
- Admin page at `/admin`
- Public client page at `/t/:slug`
- QR generation at `/api/clients/:slug/qr`
- Health check at `/api/health`

## Environment variables

- `PORT`: hosting port
- `DATABASE_URL`: PostgreSQL connection string
- `ADMIN_KEY`: long random secret for admin access

Without `DATABASE_URL`, the service uses temporary in-memory demo storage. Do not store real customer data in demo mode.

## Local setup

Install Node.js 20+, then run:

```bash
npm install
npm start
```

Open http://localhost:3000/admin.

Never commit API tokens, passwords or other secrets to GitHub.
