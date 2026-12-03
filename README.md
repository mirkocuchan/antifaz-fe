# Antifaz — mobile app

Mobile app for **Antifaz**, a chat and meet-people app where nobody sees who you are until you want them to. Built with Expo / React Native and TypeScript. 18+ only. The UI is in Spanish.

Backend: [antifaz-be](https://github.com/mirkocuchan/antifaz-be) · Website: https://antifaz.app

## Concept

When someone starts a chat with you, they show up as an anonymous user. Each person decides **what** to reveal about themselves (city, bio, photos, hobbies…) and **when**, one field at a time or all at once. Nothing is revealed automatically.

## Features

- Sign-up and login with email and password; 18+ age gate and acceptance of terms.
- Real-time 1:1 chat: live messages, typing indicator and optional read receipts.
- Discover other people, with name search and a shuffle button.
- Profile with photos, bio and location; stories that disappear after 24 hours.
- Field-by-field profile reveal inside each chat, plus private nicknames and notes.
- Blocking and reporting.
- Privacy settings (read receipts, global discovery) and in-app account deletion.
- Push notifications.
- Password recovery and change
- Blocked users list
- Edit profile

## Stack

- [Expo](https://expo.dev) (SDK 58) + React Native, TypeScript
- [expo-router](https://docs.expo.dev/router/introduction/) (file-based routing, typed routes)
- React Compiler enabled
- EAS Build for Android (`.apk` for internal testing, `.aab` for Google Play)

## Project structure

```
.
├── src/
│   ├── app/            # screens (expo-router): auth, tabs, chats, users, settings
│   ├── components/     # shared UI components
│   ├── constants/      # theme, API base URL, legal texts
│   ├── hooks/          # custom React hooks
│   └── utils/          # helpers
├── scripts/
│   └── build-site.ts   # generates the static legal pages served at antifaz.app
├── assets/             # icon, adaptive icon, splash
├── app.json            # Expo config
└── eas.json            # EAS build profiles
```

The theme is a dark palette called "Medianoche dorada" (midnight and gold), defined in `src/constants/theme.ts`.

## Getting started

```bash
npm install
npx expo start
```

Open the app with **Expo Go** on your phone and scan the QR code.

By default, in development the app talks to a backend running on your machine (`http://<your-ip>:8080`). To point it at the production API instead:

```bash
EXPO_PUBLIC_API_URL=https://api.antifaz.app npx expo start -c
```

The API base URL logic lives in `src/constants/api.ts`: `EXPO_PUBLIC_API_URL` if set, your local machine in development, and `https://api.antifaz.app` in production builds.

## Building

```bash
# Installable APK for internal testing
npx eas-cli build --platform android --profile preview

# App bundle (.aab) for Google Play
npx eas-cli build --platform android --profile production
```

The installed app embeds its JavaScript bundle, so any code change needs a new build. Use Expo Go to iterate quickly.

## Legal pages

`scripts/build-site.ts` renders the privacy policy, terms, community rules and account-deletion pages from the texts in `src/constants/`. The generated HTML is served as a static site at https://antifaz.app (from the backend repo's `prod/site`).

```bash
npx tsx scripts/build-site.ts
```

## Status

Preparing its Google Play launch (closed testing).

## Known limitations

- Push notifications on Android require Firebase (FCM) credentials, which are not configured yet.
- Push does not work inside Expo Go on Android; test it with a real build.
