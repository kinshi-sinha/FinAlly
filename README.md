# FinAlly — Her Financial Ally

> Track expenses, set savings goals, analyze pay parity, and build wealth with AI-powered insights — designed for women.

**Live demo:** https://finally-b2c32.web.app/

---

## Overview

FinAlly is a modern personal-finance web app that helps users budget, save, invest, and learn — with a friendly UI and AI guidance. It pairs an expense tracker and goal planner with market news, an investment explorer, a pay-parity analyzer, a taxation helper, government-scheme directory, and an in-app AI chatbot.

## Features

- **Dashboard** — At-a-glance overview with a 90-day spending heatmap, budget wallet, and quick insights
- **Expenses** — Add, categorize, and visualize spending over time
- **Savings & Goals** — Set targets and track progress with smooth animations
- **Investments** — Explore investment options with live market context
- **Pay Parity Analyzer** — Compare and understand pay gaps
- **Taxation Helper** — Estimate taxes and learn key concepts
- **Government Schemes** — Curated directory of relevant schemes
- **Documents Vault** — Securely view financial documents (PDF support)
- **AI Chatbot** — Floating in-app assistant powered by Google Gemini
- **Auth & Profile** — Firebase Authentication with private routes
- **Responsive UI** — Tailwind CSS, Framer Motion animations, accessible components

## Tech Stack

- **Frontend:** React 19, React Router 7, Vite 6
- **Styling:** Tailwind CSS, Framer Motion, Lucide React icons
- **Charts:** Recharts
- **PDF:** pdfjs-dist
- **Backend / Auth:** Firebase (Auth, Firestore, Hosting)
- **AI:** Google Generative AI (Gemini)
- **News & Markets:** GNews API, Alpha Vantage API
- **Testing:** Playwright
- **Notifications:** react-hot-toast

## Project Structure

```
FinAlly/
├── public/                 # Static assets
├── src/
│   ├── assets/             # Images, icons
│   ├── components/         # Reusable UI components
│   │   ├── dashboard/
│   │   ├── expenses/
│   │   ├── investments/
│   │   ├── layout/
│   │   └── ui/
│   ├── contexts/           # React context providers (auth, etc.)
│   ├── data/               # Static data / seeds
│   ├── pages/              # Route-level pages
│   ├── utils/              # Helpers
│   ├── App.jsx
│   ├── firebase.js         # Firebase init
│   ├── index.css
│   └── main.jsx
├── tests/                  # Playwright tests
├── firebase.json
├── firestore.rules
├── tailwind.config.js
├── vite.config.js
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- A Firebase project (Auth + Firestore enabled)
- API keys for Google Gemini, GNews, and Alpha Vantage

### 1. Clone & install

```bash
git clone https://github.com/<your-username>/FinAlly.git
cd FinAlly
npm install
```

### 2. Configure environment

Copy the example env file and fill in your own keys:

```bash
cp .env.example .env
```

Then edit `.env`:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_GEMINI_API_KEY=your_gemini_api_key
VITE_GNEWS_API_KEY=your_gnews_api_key
VITE_ALPHA_VANTAGE_API_KEY=your_alpha_vantage_api_key
```

> `.env` is gitignored — never commit your real keys.

### 3. Run locally

```bash
npm run dev
```

The app will be available at `http://localhost:5173`.

### 4. Build for production

```bash
npm run build
npm run preview
```

## Deployment (Firebase Hosting)

This project is deployed to Firebase Hosting at https://finally-b2c32.web.app/.

```bash
npm run build
firebase deploy
```

Firebase configuration lives in `firebase.json`, `.firebaserc`, `firestore.rules`, and `firestore.indexes.json`.

## Testing

Playwright is configured for end-to-end tests:

```bash
npx playwright test
```

## Screenshots

A sample dashboard screenshot is included in `screenshots/01-dashboard.png`.

## License

This project is for educational and portfolio purposes.

## Acknowledgements

- [Firebase](https://firebase.google.com/)
- [Google Generative AI (Gemini)](https://ai.google.dev/)
- [GNews](https://gnews.io/) & [Alpha Vantage](https://www.alphavantage.co/)
- [Tailwind CSS](https://tailwindcss.com/) & [Framer Motion](https://www.framer.com/motion/)
