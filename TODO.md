# TODO - TanStack Start → React + Vite SPA conversion

## Step 1 — Audit current TanStack/Nitro/SSR remnants
- [ ] Locate and remove any TanStack Start artifacts (routeTree.gen.ts, start/server.ts, nitro config, SSR plugins).
- [ ] Ensure current app is already client-only (BrowserRouter) and routes are via react-router-dom.

## Step 2 — Update dependencies
- [ ] Remove TanStack Start and SSR-related packages from package.json.
- [ ] Keep react-router-dom; add it only if missing.

## Step 3 — Standardize Vite/entry
- [ ] Ensure vite.config.ts is normal React/Vite + Tailwind.
- [ ] Ensure main.tsx renders React app (no server entry, no start.ts).
- [ ] Create/confirm App.tsx and main.tsx match SPA structure.

## Step 4 — Remove generated TanStack files
- [ ] Delete routeTree.gen.ts and any generated TanStack routing files.
- [ ] Delete src/server and any SSR build logic.

## Step 5 — Verify build and dev
- [ ] npm install
- [ ] npm run dev
- [ ] npm run build

## Step 6 — Vercel compatibility
- [ ] Ensure vercel.json points to dist output and build command is npm run build.
- [ ] Ensure output is dist/assets + dist/index.html (no dist/server/client).

## Step 7 — Report final changes
- [ ] Provide complete list of files removed/created.
- [ ] Provide dependencies removed/added.

