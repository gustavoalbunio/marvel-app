# Marvel App

Browse and search Marvel characters, then open a character to see their description and the comics they appear in. Data comes from the official [Marvel Comics API](https://developer.marvel.com/).

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![styled-components](https://img.shields.io/badge/styled--components-DB7093?logo=styledcomponents&logoColor=white)

## Features

- **Character list** loaded from the Marvel API. Characters without an image are filtered out
- **Search by name**: press Enter to search, with a clear button to reset the list
- **Character page** with banner, description and the comics the character appears in (cover and title)
- **Loading states** for every request
- Responsive layout with mobile detection

## Tech stack

React 18 · TypeScript · React Router v6 · styled-components · Axios · React Icons · Create React App · ESLint (Airbnb) + Prettier + EditorConfig

## Getting started

**Requirements:** Node.js 18+ and Yarn.

```bash
git clone https://github.com/gustavoalbunio/marvel-app.git
cd marvel-app
yarn
yarn start      # http://localhost:3000
```

The API client is in `src/services/api.ts`. To use your own key, create one on the [Marvel developer portal](https://developer.marvel.com/) and replace `apikey` and `hash` (`md5(ts + privateKey + publicKey)`).

## Project structure

```
src/
├── components/Loading/  # Loading indicator
├── pages/
│   ├── Characters/      # List and search
│   └── Character/       # Details and comics
├── routes/              # React Router routes
├── services/api.ts      # Axios instance for the Marvel API
└── styles/global.ts     # Global styles
```
