# Bopp’s Bar & Grill — Restaurant Website

A modern website concept for **Bopp’s Bar & Grill**, a neighborhood gathering spot at 103 E Front St in Harvard, Illinois. It puts the menu, weekly specials, location, and call-ahead options within easy reach.

## Highlights

- Browse menu categories for starters, burgers, sandwiches, fish fry, and drinks
- Weekly specials and house-favorite labels
- Call-ahead drawer, directions, and contact links
- “Open now” status calculated in the restaurant’s local Central Time zone
- Responsive layout with restaurant-specific content in `src/data/tavernData.ts`

Menu, hours, address, and phone details are maintained as site content; verify them with the business before publishing.

## Run locally

Requires Node.js and npm.

```bash
npm install
npm run dev
```

Open `http://localhost:3000`. Run `npm run build` for a production build and `npm run preview` to preview it locally.

## Built with

React, TypeScript, Vite, Tailwind CSS, and Motion. Page sections are in `src/components/`, and opening-hours logic is in `src/utils/hours.ts`.

Use `.env.example` as a reference for runtime variables, and keep real secrets in your hosting provider’s secret manager.