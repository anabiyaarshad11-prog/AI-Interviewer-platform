# AI-Interviewer-platform
# AI Interviewer Platform

An AI-powered mock interview practice app. Pick a role, category, and difficulty, answer a series of interview questions, and get instant AI-generated feedback on your responses.

## Features

- **Role-based practice** — Software Engineer, Staff Engineer, Engineering Manager, Product Manager, Data Scientist, ML Engineer, DevOps/SRE
- **Interview categories** — Behavioral, Technical, System Design, Leadership
- **Difficulty levels** — Junior, Mid, Senior, Staff+
- **Live interview flow** — timed answers, follow-up prompts, and hints
- **AI-generated feedback** — per-answer scoring, strengths, improvement areas, and suggestions
- **Results summary** — review your performance across the full interview

## Tech Stack

- [React 19](https://react.dev/)
- [Vite 8](https://vitejs.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS v4](https://tailwindcss.com/)
- [OpenAI SDK](https://github.com/openai/openai-node)
- [lucide-react](https://lucide.dev/) for icons

## Getting Started

### Prerequisites

- Node.js
- [pnpm](https://pnpm.io/)

### Installation

```bash
pnpm install
```

### Development

Start the local dev server:

```bash
pnpm dev
```

The app will be available at `http://localhost:5173` (or the port shown in your terminal).

### Build

Create a production build:

```bash
pnpm build
```

### Preview

Preview the production build locally:

```bash
pnpm preview
```

### Format

Format the codebase:

```bash
pnpm format
```

## Project Structure

```
.
├── src/
│   ├── App.tsx          # Main application component (screens, interview logic, UI)
│   ├── main.tsx         # React entry point
│   ├── index.css        # Global styles and Tailwind import
│   └── vite-env.d.ts    # Vite/TypeScript environment types
├── index.html            # HTML entry point
├── package.json           # Dependencies and scripts
├── vite.config.ts         # Vite configuration
├── tsconfig.json          # TypeScript configuration
├── AGENTS.md              # Notes for AI coding agents working on this repo
└── CLAUDE.md               # Points to AGENTS.md
```

## App Flow

1. **Landing** — choose to start a new interview
2. **Setup** — select role, category, difficulty, and number of questions
3. **Interview** — answer questions one at a time, with hints and follow-ups
4. **Analyzing** — AI evaluates your responses
5. **Results** — review scores, strengths, and areas to improve
6. 

## License

Private project — no license specified.
