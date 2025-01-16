## Prisma Setup

This project uses [Prisma](https://www.prisma.io/) as an ORM to interact with a PostgreSQL database. Follow the steps below to set up Prisma in your project.

### Installation

First, install Prisma and the PostgreSQL client:

```bash
npm install @prisma/client
npm install prisma --save-dev
```

### Initialize Prisma
Initialize Prisma in your project:

```
npx prisma init
```

This will create a [prisma](vscode-file://vscode-app/c:/Users/felip/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) directory with a schema.prisma file and update your [.env](vscode-file://vscode-app/c:/Users/felip/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) file with a DATABASE_URL entry.


## Comprehensive Guide to Using Prisma ORM with Next.js

For a comprehensive guide on using Prisma ORM with Next.js, please refer to the [Prisma Documentation](https://www.prisma.io/docs/orm/more/help-and-troubleshooting/nextjs-help).

By following these steps, you can set up Prisma with a PostgreSQL database in your Next.js project, keeping your code organized and maintainable.
