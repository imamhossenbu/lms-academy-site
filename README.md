<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="EduPro Academy Site screenshots">

# EduPro Academy Site

**Public website for each academy on the multi-tenant EduPro LMS: courses, checkout, quizzes and certificates**

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Framer%20Motion-0055FF?style=flat-square&logo=framer&logoColor=white" alt="Framer Motion">

<a href="https://github.com/imamhossenbu/lms-backend"><b>lms-backend</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/lms-admin-panel"><b>lms-admin-panel</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/lms-website"><b>lms-website</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/lms-owner-console"><b>lms-owner-console</b></a>

</div>

---

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/images/screen-1.webp" alt="An academy&#x27;s home page"><br><sub>An academy&#x27;s home page</sub></td>
<td width="50%"><img src="docs/images/screen-2.webp" alt="Course catalogue"><br><sub>Course catalogue</sub></td>
</tr>
</table>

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
