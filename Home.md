Welcome to the movie-nextjs-app wiki!

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server, with the command `npm run dev` or `yarn dev`, `pnpm dev`, `bun dev`.

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Install tailwindcss

You can visit the [tailwindcss](https://tailwindcss.com/docs/guides/nextjs) website to install tailwindcss.

```bash
npm install -D tailwindcss@latest postcss@latest autoprefixer@latest
```

This will install the latest version of Tailwind CSS, PostCSS, and Autoprefixer.


## Folder Structure

A scalable folder structure for a Next.js project should be organized in a way that promotes modularity, reusability, and maintainability. Here is a recommended folder structure:

```bash
/my-nextjs-app
|-- /public
|   |-- /images
|   |-- /fonts
|   |-- favicon.ico
|
|-- /src
|   |-- /app
|   |   |-- /components
|   |   |   |-- /common
|   |   |   |-- /layout
|   |   |   |-- /pages
|   |   |-- /hooks
|   |   |-- /services
|   |   |-- /styles
|   |   |-- /utils
|   |   |-- /pages
|   |       |-- /api
|   |       |-- /auth
|   |       |-- /dashboard
|   |       |-- _app.tsx
|   |       |-- _document.tsx
|   |       |-- index.tsx
|
|-- /tests
|   |-- /unit
|   |-- /integration
|
|-- .env
|-- .eslintrc.json
|-- .gitignore
|-- next.config.js
|-- package.json
|-- README.md
|-- tailwind.config.js
|-- tsconfig.json
```


## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.


## Streaming services used in this project

- Vidsrc (https://vidsrc.cc/)
- Vidsrc (https://vidsrc.xyz/)

The way to send the season and episode number to the video player is to use the following format:

```bash
https://vidsrc.cc/v2/embed/type/season/episode

https://vidsrc.cc/v2/embed/tv/tt0944947/1/5
```


## Authentication with NextAuth.js

This project uses [NextAuth.js](https://next-auth.js.org/) for authentication. NextAuth.js is a complete open-source authentication solution for Next.js applications.

### Installation

To install NextAuth.js, run the following command:

```bash
npm install next-auth
```

### Configuration

NextAuth.js uses a configuration object to define the authentication providers and options. You can create a `pages/api/auth/[...nextauth].ts` file to configure NextAuth.js.

```bash
// filepath: /c:/Users/felip/Documents/PLATZI/React/movie-nextjs-app/pages/api/auth/[...nextauth].ts
import NextAuth from "next-auth";
import Providers from "next-auth/providers";

export default NextAuth({
  providers: [
    Providers.Google({
      clientId: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    }),
    // Add more providers here
  ],
  // Optional: Add custom pages
  pages: {
    signIn: '/auth/signin',
    signOut: '/auth/signout',
    error: '/auth/error', // Error code passed in query string as ?error=
    verifyRequest: '/auth/verify-request', // (used for check email message)
    newUser: null // If set to null, new users will be directed to the signIn page
  },
  // Optional: Add callbacks
  callbacks: {
    async signIn(user, account, profile) {
      return true;
    },
    async redirect(url, baseUrl) {
      return baseUrl;
    },
    async session(session, user) {
      return session;
    },
    async jwt(token, user, account, profile, isNewUser) {
      return token;
    }
  }
});
```

### Usage   

To use NextAuth.js in your application, you can create a `pages/api/auth/[...nextauth].ts` file and import the `NextAuth` function from the `next-auth` package.

```bash
import { useSession, signIn, signOut } from "next-auth/client";

export default function Component() {
  const [session, loading] = useSession();

  return (
    <div>
      {!session && (
        <>
          Not signed in <br />
          <button onClick={() => signIn()}>Sign in</button>
        </>
      )}
      {session && (
        <>
          Signed in as {session.user.email} <br />
          <button onClick={() => signOut()}>Sign out</button>
        </>
      )}
    </div>
  );
}
```

