# Fast React Pizza

A sample pizza-ordering interface built with React, Vite, React Router and Redux
Toolkit. Browse the menu, manage a cart and follow a demo order.

## Run locally

```sh
npm ci
npm run dev
```

Open the URL Vite prints (usually http://localhost:5173). The demo menu and
orders rely on a remote course API; use fictional information and avoid placing
test orders against that API for automated verification.

`npm run build` creates the static output in `dist/`; `npm run preview` serves
that output locally. The Vercel configuration serves the app shell for direct
visits to the menu, cart, new order and order detail routes.
