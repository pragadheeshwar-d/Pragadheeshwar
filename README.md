<div align="center">

# Pragadheeshwar D — Portfolio

**Aspiring Ethical Hacker & AI Enthusiast**

[![Next.js](https://img.shields.io/badge/Next.js-16.2-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://sdk.vercel.ai/)

A modern, interactive developer portfolio built with **Next.js App Router**, **Tailwind CSS v4**, **Framer Motion**, and an integrated **AI Portfolio Assistant** powered by the **Vercel AI SDK** & **Google Gemini**.

[GitHub](https://github.com/pragadheeshwar-d) • [LinkedIn](https://www.linkedin.com/in/pragadheeshwar-d/) • [Codolio](https://codolio.com/profile/pragadheesh/problemSolving) • [Email](mailto:pragadheesh06112007@gmail.com)

</div>

---

## ✨ Features

- **Multi-Page App Router Architecture** — Dedicated routes for Home, About, Skills, Projects, Coding Profile, Certificates, Timeline, and Contact.
- **AI Portfolio Assistant (`/api/chat`)** — Streaming chatbot powered by `@ai-sdk/google` and `ai` that answers visitor questions using centralized portfolio context.
- **Competitive Programming Integration (`/api/codolio-stats`)** — Showcases problem-solving stats and badges across LeetCode, GeeksforGeeks, CodeChef, Codeforces, and Codolio.
- **Smooth Motion & Glassmorphism UI** — Built with Framer Motion animations, typing effects (`react-type-animation`), and responsive glassmorphic cards.
- **Theme Switching** — Built-in light/dark theme provider.
- **Centralized Content Management** — All personal info, skills, projects, certificates, and timeline data live in [`src/data/content.ts`](src/data/content.ts).
- **SEO Ready** — Includes dynamic [`robots.ts`](src/app/robots.ts) and [`sitemap.ts`](src/app/sitemap.ts).

---

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Framework** | Next.js `16.2.9` (App Router), React `19.2.4`, TypeScript `5` |
| **Styling & UI** | Tailwind CSS `v4`, `clsx`, `tailwind-merge`, `lucide-react`, `react-icons` |
| **Animations** | `framer-motion`, `react-type-animation` |
| **AI & APIs** | Vercel AI SDK (`ai`, `@ai-sdk/react`, `@ai-sdk/google`) |
| **Linting** | ESLint `9` (`eslint-config-next`) |

---

## 📁 Project Structure

```text
src/
├── app/
│   ├── about/              # About page
│   ├── api/
│   │   ├── chat/           # Streaming AI assistant endpoint
│   │   └── codolio-stats/  # Coding profile stats endpoint
│   ├── certificates/       # Certificates showcase
│   ├── coding-profile/     # Competitive programming stats
│   ├── contact/            # Contact page
│   ├── projects/           # Projects showcase
│   ├── skills/             # Technical skills breakdown
│   ├── timeline/           # Journey & milestones
│   ├── layout.tsx          # Root layout & metadata
│   ├── page.tsx            # Home page
│   ├── robots.ts           # Robots configuration
│   └── sitemap.ts          # Sitemap generator
├── components/
│   ├── sections/           # Page section components (Hero, About, Projects, etc.)
│   ├── ui/                 # Reusable UI primitives (Button, GlassCard)
│   ├── Chatbot.tsx         # Floating AI assistant widget
│   └── ThemeProvider.tsx   # Theme context provider
└── data/
    └── content.ts          # Central portfolio content & links
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/pragadheeshwar-d/Pragadheeshwar.git
cd Pragadheeshwar
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the root directory to enable the AI assistant:

```env
GOOGLE_GENERATIVE_AI_API_KEY=your_gemini_api_key_here
```

### 4. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📜 Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Next.js development server |
| `npm run build` | Builds the application for production |
| `npm run start` | Starts the production server |
| `npm run lint` | Runs ESLint across the codebase |

---

## 📬 Connect

- **GitHub:** [@pragadheeshwar-d](https://github.com/pragadheeshwar-d)
- **LinkedIn:** [Pragadheeshwar D](https://www.linkedin.com/in/pragadheeshwar-d/)
- **LeetCode:** [Pragadheeshwar-06](https://leetcode.com/u/Pragadheeshwar-06/)
- **Codeforces:** [pragadheesh](https://codeforces.com/profile/pragadheesh)
- **CodeChef:** [pragadhees_06](https://www.codechef.com/users/pragadhees_06)
- **Email:** [pragadheesh06112007@gmail.com](mailto:pragadheesh06112007@gmail.com)

---

<div align="center">
  <sub>Built with Next.js & Tailwind CSS by Pragadheeshwar D</sub>
</div>
