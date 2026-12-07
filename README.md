# Online Course Platform

**A full-stack, type-safe platform for creating and publishing your own online courses, built on the T3 stack.**

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![tRPC](https://img.shields.io/badge/tRPC-398CCB?logo=trpc&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![NextAuth](https://img.shields.io/badge/Auth-NextAuth.js-purple)
![Mantine](https://img.shields.io/badge/UI-Mantine-339AF0?logo=mantine&logoColor=white)

A creator-side dashboard for managing courses, with direct-to-S3 uploads so large media never passes through the app server.

## Features

- **Authentication** with NextAuth.js and a Prisma adapter
- **Admin dashboard** with a courses list, course detail editor and analytics page
- **End-to-end type safety**: tRPC routers validated with Zod, shared types from Prisma to the UI
- **Rich-text editing** with TipTap
- **Presigned S3 uploads** (`@aws-sdk/s3-presigned-post`) for course media, with a Mantine dropzone
- **Validated environment** with `@t3-oss/env-nextjs`, so the app fails fast on bad config
- **Route protection** through Next.js middleware

## Tech stack

Next.js (pages router), React, TypeScript, tRPC, Prisma, NextAuth.js, Mantine, TipTap, TanStack Query, AWS S3, Zod.

## Getting started

```bash
git clone https://github.com/KalpChaudhary/online-course-platform.git
cd online-course-platform
npm install
cp .env.example .env     # fill in database, NextAuth and AWS values
npx prisma db push
npm run dev
```

Open http://localhost:3000.

## Project structure

```
src/
  pages/            Routes, dashboard pages, tRPC and NextAuth API handlers
  server/api/       tRPC routers (course, ...) and context
  components/       Dashboard shell and layouts
  utils/            tRPC client, image URL helper
prisma/             Database schema
```

MIT licensed.

---

Built by [Kalp Chaudhary](https://github.com/KalpChaudhary).
