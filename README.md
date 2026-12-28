# Multi-language Company Website (React + Vite)

A multi-page company website built with React, TypeScript and Vite. The site is written in German and set up for translation with i18next, with pages for the product, case studies, blog, news and job openings.

**Live demo:** [ai-movies.vercel.app](https://ai-movies.vercel.app)

## Features

- Home, product, about us, FAQ and contact pages
- Case studies, blog and news sections
- Careers page with individual job description pages
- Translations loaded on demand with i18next
- Client-side routing with React Router
- Animated sections and carousels
- Responsive layout built with Tailwind CSS

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | React 18, TypeScript, Vite |
| Routing | React Router |
| UI | Tailwind CSS, NextUI, Headless UI, Heroicons |
| Motion | Framer Motion, React Slick |
| Translation | i18next, react-i18next, i18next-http-backend |
| Hosting | Vercel |

## Project structure

```
src/
├── pages/          # startseite (home), produkt, case-studies, blog, news, jobs, about-us, faq, contact
├── components/     # header, footer, sliders, page sections
├── i18n.ts         # translation setup
└── App.tsx         # routes
```

## Getting started

```bash
git clone https://github.com/aizaz-dev/ai-movies.git
cd ai-movies
npm install
npm run dev
```

Build for production with `npm run build`.

## Author

Built by [Azaz Khan](https://github.com/aizaz-dev) at [Athena Sols](https://athenasols.com).
