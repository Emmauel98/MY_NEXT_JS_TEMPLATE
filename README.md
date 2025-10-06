This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.


# 🧭 Next.js Navigation & Routing Guide

This guide explains how to handle navigation in **Next.js**, especially if you’re coming from a **React + React Router** background.

---

## 🚀 Overview

Unlike regular React apps that use `react-router-dom`, **Next.js has a built-in file-based routing system**.  
You don’t need to install or configure a router manually — your file structure defines your routes automatically.

---

## 📁 Folder Structure → Routes

The folders and files inside your `app/` (or `pages/`) directory determine your routes.

Example:

```
app/
├─ page.tsx → /
├─ about/
│ └─ page.tsx → /about
├─ users/
│ ├─ page.tsx → /users
│ └─ [id]/
│ └─ page.tsx → /users/:id

```


| Path | File |
|------|------|
| `/` | `app/page.tsx` |
| `/about` | `app/about/page.tsx` |
| `/users` | `app/users/page.tsx` |
| `/users/123` | `app/users/[id]/page.tsx` |

✅ No route configuration or `react-router` setup required.

---

## 🔗 Navigation Between Pages

Use the built-in `Link` component from `next/link` for navigation:

```tsx
import Link from "next/link";

export default function Home() {
  return (
    <main>
      <h1>Home</h1>
      <Link href="/about">Go to About Page</Link>
    </main>
  );
}

```

##### Next.js automatically prefetches linked pages for faster navigation.

## 🔄 Programmatic Navigation

To navigate programmatically (e.g., after a form submission), use the useRouter() hook.

## App Router (Next.js 13+): 

```tsx

"use client";
import { useRouter } from "next/navigation";

export default function FormPage() {
  const router = useRouter();

  function handleSubmit() {
    // Example action...
    router.push("/dashboard");
  }

  return <button onClick={handleSubmit}>Go to Dashboard</button>;
}

```


### Pages Router (Next.js 12 and below):

```tsx

import { useRouter } from "next/router";

```

## 🧩 Dynamic Routes

Dynamic routes are created by wrapping parameters in square brackets:

**File**: `app/users/[id]/page.tsx`

```tsx

export default function UserPage({ params }: { params: { id: string } }) {
  return <h1>User ID: {params.id}</h1>;
}


```

Visiting `/users/42` renders:

```bash

User ID: 42

```