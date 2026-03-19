# Implementation Plan: Argentine Roast Generator

## Goal Description
Build a fullstack web application using Next.js where users can pay $5 to get roasted with a viral Argentine attitude. The app will use Stripe for payments, Gemini for generating the roasts, and Supabase to store the history of generated content. It will feature a vibrant, meme-style aesthetic and a simple admin panel, fully deployable to Vercel.

## User Review Required
> [!IMPORTANT]
> **API Keys Required**: To fully test this locally and deploy, we will need:
> 1. Stripe Test API Keys (Publishable/Secret)
> 2. Supabase URL & Anon Key (Create a new Supabase project)
> 3. Google Gemini API Key
> For now, I will build out the UI and logic with mock integrations where keys are missing unless you provide them. We will use Stripe as the payment provider since it's universally standard and easy to mock in development.

## Proposed Changes

### Project Foundation
- Initialize Next.js app at `scratch/roast-app`.
- Setup Tailwind CSS for styling.
- Install `@supabase/supabase-js`, `stripe`, `@google/generative-ai`, and `lucide-react`.

### Database
- **Supabase Schema**: A simple `roasts` table: `id`, `user_description`, `generated_roast`, `payment_status`, `created_at`.

### Core Features
- **Home Page**: A bold, attractive landing page with a text area "Describite o pasá tu IG, te vamos a destruir amablemente."
- **Next.js Server Actions / API Routes**:
  - `/api/checkout`: Creates a Stripe Checkout Session for $5.
  - `/api/webhook`: Listens to Stripe events, updates Supabase to `paid`, and triggers Gemini.
  - `/api/generate`: Uses Gemini with a strong system prompt (e.g., "Sos un tuitero argentino picante, porteño, que bardea con carisma, lunfardo, usando 'che', 'boludo', referencias a la Manaos, etc. Tu objetivo es hacer un roast...").
- **Result Page**: Shows the generated roast, styled like a viral meme card. Adding "Share to X (Twitter) / WhatsApp" buttons.
- **Admin Panel**: A `/admin` route (password protected or simple mock login) that fetches and displays all rows from Supabase.

## Verification Plan

### Automated Tests
- Type checking (`tsc --noEmit`).
- Linting for common errors.

### Manual Verification
- Test the form submission.
- Click the "Pay" block (using Stripe test mode).
- Verify the generated roast tone is appropriate (Argentine slang).
- Verify database correctly stores the entry.
- Test social share links.
