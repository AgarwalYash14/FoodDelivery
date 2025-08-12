## Fast Food — Expo + Appwrite Food Ordering App

Elegant food ordering demo built with Expo Router, React Native, NativeWind (Tailwind), Zustand, and Appwrite for auth and data. Includes search with filters, cart management, custom fonts, and Sentry monitoring.


### Highlights
- Expo Router tabs (Home, Search, Cart, Profile) with a custom tab bar
- Email/password auth with Appwrite, user profile document + avatar
- Menu browsing with search and category filters
- Cart with quantity, price calc, and customizations (Zustand store)
- TypeScript-first, NativeWind utility classes, custom Quicksand fonts
- Sentry for error tracking and mobile replay

## Tech Stack
- Expo SDK, React Native, React 19, TypeScript
- Expo Router, React Navigation, NativeWind (Tailwind CSS for RN)
- Zustand for state management
- Appwrite (react-native-appwrite) for auth, DB, and storage
- Sentry React Native

## Getting Started

Prereqs:
- Node.js 18+ and npm
- An Appwrite project (self-hosted or Appwrite Cloud)

Install dependencies:

```powershell
npm install
```

Start the app (choose Android, iOS, or Web in the Expo dev tools):

```powershell
npx expo start
```

## Environment Variables

This app reads public runtime env from Expo (EXPO_PUBLIC_*). Create a .env file in the project root:

```env
EXPO_PUBLIC_APPWRITE_ENDPOINT=https://cloud.appwrite.io/v1
EXPO_PUBLIC_APPWRITE_PROJECT_ID=your-project-id
```

Notes
- Variables prefixed with EXPO_PUBLIC_ are embedded in the bundle (not secret).
- Update any values from lib/appwrite.ts that are project-specific (IDs below).

## Appwrite Setup

Update the IDs in `lib/appwrite.ts` to match your Appwrite project or adjust your project to match these:

```ts
databaseId: '68629ae60038a7c61fe4'
bucketId: '68643e170015edaa95d7'
userCollectionId: '68629b0a003d27acb18f'
categoriesCollectionId: '68643a390017b239fa0f'
menuCollectionId: '68643ad80027ddb96920'
customizationsCollectionId: '68643c0300297e5abc95'
menuCustomizationsCollectionId: '68643cd8003580ecdd8f'
```

Minimum schema (field names used by the app):
- users (userCollectionId): name (string), email (string), accountId (string), avatar (string)
- categories: name (string), description (string)
- customizations: name (string), price (number), type (string)
- menu: name (string), description (string), image_url (string), price (number), rating (number), calories (number), protein (number), categories (string or relation to categories)
- menu_customizations: menu (string/relation to menu), customizations (string/relation to customizations)

Storage bucket (bucketId):
- Publicly readable or serve via getFileViewURL (used by the app). Images are accessed with the project query param.

Auth:
- Enable Email/Password provider. The app uses `Account.createEmailPasswordSession`.

## Optional: Seed Demo Data

A seeding script exists at `lib/seed.ts` using the remote images in `lib/data.ts`.

1) Ensure the collections and bucket from the IDs above exist.
2) Make sure your `.env` has EXPO_PUBLIC_APPWRITE_* set for your project.
3) Run with ts-node (one-time install in this repo):

```powershell
npm install -D ts-node typescript
npx ts-node ./lib/seed.ts
```

If using Node < 18, install a fetch polyfill or upgrade Node.

## Run Targets

```powershell
# start in interactive mode
npx expo start

# platform shortcuts
npm run android
npm run ios
npm run web

# lint
npm run lint
```

## Project Structure

- app/ — Expo Router routes
	- (auth)/sign-in.tsx, sign-up.tsx
	- (tabs)/index.tsx, search.tsx, cart.tsx, profile.tsx
- components/ — UI components (MenuCard, SearchBar, Filter, CartItem, etc.)
- store/ — Zustand stores (auth, cart)
- lib/ — Appwrite client, hooks, seed/data
- assets/ — Icons, images, fonts

## Sentry

Sentry is initialized in `app/_layout.tsx`. Replace the DSN and settings with your own, or disable during local development if not needed.

## Troubleshooting
- Images not loading: ensure `EXPO_PUBLIC_APPWRITE_PROJECT_ID` is set and the bucket allows file viewing; the app appends `?project=...` to image URLs.
- Empty results in Search: verify categories/menu collections have data and the `categories` field in menu documents references a valid category ID.
- Auth redirect loop: confirm your session is created and `getCurrentUser` returns a user document in the users collection.

## License

No license specified. Add one if you plan to distribute.

