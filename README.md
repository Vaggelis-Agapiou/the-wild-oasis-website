# The Wild Oasis Website

![MIT License](https://img.shields.io/badge/License-MIT-green.svg)

The Wild Oasis is a cabin reservation website where guests can explore cabins, check availability, and manage their bookings.

## Tech Stack

- Next.js 14
- React 18
- NextAuth.js
- Supabase
- Tailwind CSS
- date-fns
- React DayPicker
- Heroicons

## Features

- Browse cabins and view cabin details
- Check availability and select reservation dates
- Sign in with Google
- Create, update, and cancel reservations
- Manage guest profile information
- Responsive design

## Prerequisites

Before getting started, make sure you have:

- Node.js 18.17 or newer
- npm
- A Supabase project
- Google OAuth credentials
- A REST Countries API key

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Vaggelis-Agapiou/the-wild-oasis
cd the-wild-oasis
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root:

```env
AUTH_SECRET=your_auth_secret
AUTH_GOOGLE_ID=your_google_client_id
AUTH_GOOGLE_SECRET=your_google_client_secret
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_api_key
RESTCOUNTRIES_API_KEY=your_restcountries_api_key
```

Configure your Google OAuth application with this local callback URL:

```text
http://localhost:3000/api/auth/callback/google
```

### 4. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Deployment

The app is live at [the-wild-oasis-website-mu-puce.vercel.app](https://the-wild-oasis-website-mu-puce.vercel.app).

Deployed via [Vercel](https://vercel.com). Pushes to `main` automatically trigger a new deployment.
