# Ontario Window Cleaners

> **Demo.** This is a portfolio prototype. It is not a live business website or in production. The form has no production backend and the testimonials and business claims are sample content.

## Overview

I made this as a landing-page prototype for an Ontario window cleaning business. I wanted visitors to be able to see what the company offers and find the quote form quickly.

## How it works

The demo includes a responsive menu, service cards, a testimonial carousel, and a sample quote form. It demonstrates the front-end experience without collecting live customer data.

## Key features

- **Responsive layout.** The menu, service cards, and contact section adapt to mobile, tablet, and desktop.
- **Interactive sections.** The mobile menu, testimonial carousel, and hover states demonstrate how visitors move through the page.
- **Reusable React components.** The header, hero, services, testimonials, contact form, and footer each have their own component.
- **Page foundations.** The prototype uses semantic HTML, labelled form inputs, metadata, and lazy loading.

## Built with

React · TypeScript · Tailwind CSS · shadcn/ui · Lucide React · Vite

[View the prototype](https://onterioclean.netlify.app/)

## Project structure

```bash
ontario_clean/
├── src/
│   ├── components/                  # Contains all reusable and page-specific React components
│   │   ├── ui/                      # Smaller UI elements like buttons, cards, badges, etc.
│   │   ├── Header.tsx              # Navigation bar with logo and links
│   │   ├── HeroSection.tsx         # Eye-catching intro with CTA; first section users see
│   │   ├── AboutSection.tsx        # Brief overview of the company, vision, and values
│   │   ├── ServicesSection.tsx     # Placeholder for services (can be extended or removed)
│   │   ├── TestimonialsSection.tsx # Client feedback section with quotes and ratings
│   │   ├── ContactSection.tsx      # Contact form and company contact details
│   │   └── Footer.tsx              # Footer with links, legal info, and possibly social icons
│   ├── assets/                     # Static assets such as images, icons, and logos
│   ├── lib/                        # Utility functions, helpers, or service integrations
│   ├── App.tsx                     # Main component that wraps and routes all sections
│   └── main.tsx                    # Entry point that mounts React app to the DOM
├── public/                         # Static files served as-is (like favicon, meta files)
├── index.html                      # HTML template injected by Vite during build
├── package.json                    # Project metadata, scripts, and dependency list
├── tailwind.config.js             # TailwindCSS customization and theme settings
├── tsconfig.json                  # TypeScript compiler settings
└── vite.config.ts                 # Vite build configuration
```

[Back to projects](../README.md)

---

<p align="center">
  <strong>Want to talk about a project?</strong><br>
  <a href="mailto:rania.jarral@prax.company"><kbd>EMAIL ME</kbd></a>
  &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/in/rania-jarral/"><kbd>CONNECT ON LINKEDIN</kbd></a>
</p>
