# FlashRent — Kimi K3.2 Flash Usage Rental

Full frontend + backend with real Stripe Checkout.

## Setup

1. Get Stripe test keys from https://dashboard.stripe.com/test/apikeys
2. In `backend/`, copy `.env.example` to `.env` and add your `STRIPE_SECRET_KEY`
3. `cd backend && npm install && npm start`
4. Open http://localhost:3000

## Structure
- `backend/server.js` — Express + Stripe Checkout
- `public/index.html` — main site
- `public/success.html` — post-payment page

Use test card `4242 4242 4242 4242`.