# Working on Weather

A single-page weather search styled as an old TV forecast. React 18, TypeScript, Vite 4. No backend and no tests.

## Check your change

- `npm run lint`: ESLint. Warnings fail it.
- `npm run build`: type check, then the Vite build.

There is no test runner. Don't add one unless the task asks for it.

## Where things are

- `src/App.tsx`: search, the WeatherAPI.com request and its errors.
- `src/components/`: `SlideShow` (the three forecast slides), `Ticker`, `Clock`.
- `src/types/main.d.ts`: the global `WeatherData` type. Add a field there before using it.
- `src/App.css`: component styles, with names like `slide__title` and `panel--error`.

## Rules

- The API key comes from `VITE_WEATHER_API_KEY` in an uncommitted `.env`. Everything named `VITE_…` ends up in the browser, so never put a real secret there.
- Search must work without Google Maps. Places only adds suggestions when its script is loaded.
- Show a readable message for every failed request; keep the handling of unknown places and rejected keys.
- Temperatures and wind are in °F and mph.
