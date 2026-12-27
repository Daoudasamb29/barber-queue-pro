# Barber Queue Pro 💈

> Gestion de file d'attente et de comptabilité pour salons de coiffure : file en temps réel, QR code d'accès et espace barbier.

## ✨ Fonctionnalités

- 💈 **Espace barbier** : inscription, connexion, configuration du salon avec **QR code**
- 🧾 **File d'attente en temps réel** par salon et par barbier (`src/lib/queue.ts`)
- 📱 **Page client** : rejoindre la file via un lien/QR (`/shop/:shopId` et `/shop/:shopId/join/:barberId`)
- 📊 **Tableau de bord** barbier : file, clients et activité
- 💰 **Comptabilité** : recettes, exports PDF (jsPDF) et Excel (xlsx)
- 📈 Graphiques (Recharts)
- 📲 PWA (manifest) — déploiement **Cloudflare Workers** (Wrangler)

## 🧱 Stack

TanStack Start · TanStack Router · React · TypeScript · Vite · Tailwind CSS · Supabase · Cloudflare Workers · qrcode.react · jsPDF · xlsx · Recharts · Zod

## 🚀 Installation

```bash
git clone https://github.com/Daoudasamb29/barber-queue-pro.git
cd barber-queue-pro
bun install            # ou npm install
cp .env.example .env   # SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY, …
bun run dev            # ou npm run dev
```

Déploiement Cloudflare :

```bash
bun run build
wrangler deploy
```

## 🔐 Sécurité

- Ne jamais committer `.env` (ignoré par git).
- La clé `SUPABASE_SERVICE_ROLE_KEY` est strictement serveur : ne l'exposez jamais côté client.

## 📁 Structure

```
src/routes/                 → routes TanStack : accueil, barbier (login, register, setup, dashboard, accounting), shop
src/lib/queue.ts            → logique de file d'attente
src/integrations/supabase/  → clients Supabase (client / serveur / auth)
supabase/                   → migrations et configuration
```

## 👤 Auteur

**Papa Daouda Samb** — [Portfolio](https://daoudasamb29.github.io/Portfolio/) · devosamb@gmail.com
