# mobile-web-list-app

A simple list app that works on a phone and in a web browser, with a small server that saves the list.

**Status:** finished with. Made in June 2025 to try out these tools. The web version still built when I tidied this up in December 2026. I couldn't test the server.

## What it does

You type an item and press Add, and it joins the list. The list is saved on the server, so the phone and the browser show the same one. You can't edit or delete items.

## How it's built

Both parts are in TypeScript.

| Folder | What it does |
|---|---|
| `apps/expo-app/` | The app, made with Expo and React Native |
| `backend/` | The server, made with Express. It saves the list in an SQLite database using Prisma. |

## How to run it

You need Node.js and Yarn. Start the server first:

```
cd backend
yarn install
yarn prisma generate
yarn prisma migrate deploy
yarn build
yarn start
```

Then start the app in another terminal:

```
cd apps/expo-app
yarn install
yarn start
```

Press `w` for the web version, or scan the code with the Expo Go app on a phone.

## Notes to self

- On Android, change `BASE_URL` in `apps/expo-app/app/index.tsx` to the computer's own IP address first.
- `backend/prisma/dev.db` has a few made-up items in it, so the list isn't empty.
