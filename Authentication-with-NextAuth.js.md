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



If you're using Next.js 13.2 or above with the new App Router (app/), you can leverage Route Handlers for initialization. Refer to the official NextAuth.js guide for more details: [Route Handlers Initialization](https://next-auth.js.org/configuration/initialization#route-handlers-app)


## Configuration with Route Handlers (Next.js 13.2+)


If you're using Next.js 13.2 or above with the App Router, you can initialize NextAuth.js using Route Handlers. This approach offers a more modern way to handle authentication requests within the app directory.


```bash
// filepath: app/api/auth/[...nextauth]/route.ts
import NextAuth from "next-auth";
import Providers from "next-auth/providers";

export const authOptions = {
    providers: [
      Providers.Google({
        clientId: process.env.GOOGLE_CLIENT_ID,
        clientSecret: process.env.GOOGLE_CLIENT_SECRET,
      }),
      // Add more providers here
    ],
    // ... other configuration options if needed
  };

const handler = NextAuth(authOptions);
export { handler as GET, handler as POST };
```
For detailed instructions and advanced configuration options, refer to the official NextAuth.js guide: [Route Handlers Initialization](https://next-auth.js.org/configuration/initialization#route-handlers-app)


## Add Google Provider

https://next-auth.js.org/providers/google 

Configuration
https://console.developers.google.com/apis/credentials

The "Authorized redirect URIs" used when creating the credentials must include your full domain and end in the callback path. For example;

For production: https://{YOUR_DOMAIN}/api/auth/callback/google
For development: http://localhost:3000/api/auth/callback/google

```js
import GoogleProvider from "next-auth/providers/google";
...
providers: [
  GoogleProvider({
    clientId: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET
  })
]
...
```



