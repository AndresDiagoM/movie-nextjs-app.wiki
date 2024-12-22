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
