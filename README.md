# EduPro Academy Site

Public website for each academy on the multi-tenant EduPro LMS: courses, checkout, quizzes and certificates. Built with Next.js.

## Features

- Course catalogue and instructor pages
- Checkout
- Learning area with lessons, quizzes and assignments
- Student dashboard and PDF certificates

## Tech stack

Next.js, TypeScript, Tailwind CSS, React Hook Form, Zod

## Run locally

```bash
git clone https://github.com/imamhossenbu/lms-academy-site.git
cd lms-academy-site
npm install
```

Create a `.env.local` file with your own values:

```env
API_URL=
NEXT_PUBLIC_API_URL=
NEXT_PUBLIC_PLATFORM_URL=
ACADEMY_ROOT_DOMAIN=
DEFAULT_ACADEMY_SLUG=
ALLOW_ACADEMY_PARAM=
```

Then start it:

```bash
npm run dev
```

The development server runs on http://localhost:3003.

## Related repositories

- [lms-backend](https://github.com/imamhossenbu/lms-backend): Backend for EduPro, a multi-tenant LMS with AI features: courses, certificates, billing and academy sites. NestJS, Prisma and PostgreSQL.
- [lms-admin-panel](https://github.com/imamhossenbu/lms-admin-panel): Admin panel for the EduPro LMS: courses, curriculum, assignments, certificates and analytics. Next.js, TypeScript and Redux Toolkit.
- [lms-website](https://github.com/imamhossenbu/lms-website): Marketing website for EduPro, a multi-tenant LMS: features, pricing, blog and checkout. Next.js and Tailwind CSS.
- [lms-owner-console](https://github.com/imamhossenbu/lms-owner-console): Platform-owner console for the EduPro LMS: institutions, subscriptions, invoices, plans and custom domains. Built with Next.js.
