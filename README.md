# GIFs App — Angular

GIF browsing and search application powered by the GIPHY API. It showcases modern Angular patterns — Signals, `computed`, `effect`, RxJS, and lazy-loaded routes — with trending GIFs, keyword search, infinite scroll, and a persistent search history.

**Live demo:** [gifsa-app-angular20.netlify.app](https://gifsa-app-angular20.netlify.app/)

## Features

- Trending GIFs feed loaded from GIPHY, with infinite scroll that fetches the next page near the bottom.
- Keyword search with results rendered as a responsive GIF grid.
- Search history kept in a signal, deduplicated, capped at 10 entries, and persisted in `localStorage` through an `effect`.
- History page that re-runs a previous search from the route parameter.
- Lazy-loaded pages (`loadComponent`) inside a dashboard layout with a side menu.
- Scroll-position restoration per page via a shared scroll-state service.
- API responses mapped to a lean UI model (`id`, `title`, `url`).

## Tech Stack

| Area | Technology |
| --- | --- |
| Framework | Angular 21.2 (standalone components) |
| Language | TypeScript 5.9 |
| Reactivity | Angular Signals (`signal`, `computed`, `effect`), RxJS 7.8 |
| HTTP | Angular `HttpClient` (`provideHttpClient` with fetch) |
| Styling | Tailwind CSS 4.2, daisyUI 5.5 |
| Testing | Vitest 4 (via Angular CLI) |
| External API | GIPHY API |

## Architecture

```text
src/app/
├── app.routes.ts                 # Lazy-loaded routes under the dashboard layout
├── gifs/
│   ├── components/               # Side menu, GIF list, and list item
│   ├── interfaces/               # GIPHY response and GIF models
│   ├── mapper/                   # GIPHY-to-UI mapping
│   ├── pages/
│   │   ├── trending-page/        # Trending feed with infinite scroll
│   │   ├── search-page/          # Keyword search
│   │   └── gif-history/          # Results for a history entry
│   └── services/giphs.service.ts # GIPHY requests + search-history state
└── shared/                       # Scroll-state service
```

`GiphsService` is the single source of truth: it holds trending GIFs, search history, and per-query result caches in signals, and derives the visible history keys with `computed`.

## Routes

| Route | Screen |
| --- | --- |
| `/` | Redirects to `/dashboard/trending` |
| `/dashboard/trending` | Trending GIFs with infinite scroll |
| `/dashboard/search` | Search GIFs by keyword |
| `/dashboard/history/:query` | Results for a previous search |
| Any other path | Redirects to `/dashboard/trending` |

## Getting Started

### Prerequisites

- Node.js and npm compatible with Angular 21
- A GIPHY API key ([developers.giphy.com](https://developers.giphy.com/))

### Environment Configuration

Set your own key in `src/environments/environment.ts`:

```ts
export const environment = {
  production: false,
  giphyApiKey: '<your-giphy-api-key>',
};
```

> A key is currently committed in that file for convenience. Replace it with your own and avoid committing real keys to public repositories.

### Install and Run

```bash
npm install
npm start
```

`npm start` runs `ng serve`; open `http://localhost:4200/`. The dev server reloads on file changes.

## API Integration

All requests go to `https://api.giphy.com/v1/gifs` with the key sent as the `api_key` query parameter:

| Endpoint | Used for |
| --- | --- |
| `GET /trending` | Trending feed (paginated with `limit`/`offset`) |
| `GET /search` | Keyword search (`q`, `limit`) |

Responses are mapped from the GIPHY payload to `{ id, title, url }`, preferring the `original` image rendition.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the development server (`ng serve`) |
| `npm run build` | Production build (`ng build`) |
| `npm run watch` | Development build in watch mode |
| `npm test` | Run unit tests (`ng test`, Vitest) |

## Testing

```bash
npm test
```

The only existing spec is the generated root-component test (`src/app/app.spec.ts`), which verifies that the app component is created. The service, pages, and history logic do not have dedicated tests yet, and no coverage is measured.

## Project Status

The app is functional end to end — trending, search, history, and infinite scroll — and is deployed as a live demo. Possible next steps include moving the API key out of the repository, adding error/empty states for failed GIPHY requests, and expanding test coverage.

## Author

**Angel Josué Martínez Castro**

- GitHub: [angelmartinezcastrojs-dev](https://github.com/angelmartinezcastrojs-dev)
- LinkedIn: [Angel Josué Martínez Castro](https://www.linkedin.com/in/angel-josu%C3%A9-mart%C3%ADnez-castro-3804121a9/)
