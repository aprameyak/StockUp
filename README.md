# StockUp

A kitchen pantry manager built with Next.js and Firebase.

## Overview

StockUp tracks food inventory. It stores pantry data in Firebase Firestore and gives a Material UI interface for adding items, updating quantities and removing entries.

## Features

- Add, update and remove pantry items with quantities
- Firestore-backed storage that syncs across sessions and devices
- Material UI components with a responsive layout
- Vercel Analytics
- Static export for hosting on Cloudflare

## Tech Stack

- **Language:** TypeScript
- **Framework:** Next.js, React, Material UI
- **Database:** Firebase Firestore
- **Tools:** Vercel Analytics, Wrangler (Cloudflare static assets)

## Architecture

`app/page.tsx` renders the pantry UI and `firebase.ts` configures the Firestore client. With `STATIC_EXPORT` set, Next.js builds a static `out/` directory that Wrangler serves as assets.

## Getting Started

### Prerequisites

- Node.js and npm
- A Firebase project with Firestore

### Installation

```sh
git clone https://github.com/aprameyak/StockUp.git
cd StockUp
npm install
```

### Usage

Put your Firebase configuration in `firebase.ts`, then run:

```sh
npm run dev
```

Live site: https://stockup.aprameyakannan.com

## License

MIT. See [LICENSE](LICENSE).
