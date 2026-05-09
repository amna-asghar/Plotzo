# Plotzo — Implementation Plan

Phased delivery aligned with the SRS brief while preserving MongoDB + Prisma + Socket.io + React map workflows.

## Phase 1 — Analysis (completed)

- Map routes, controllers, Prisma schema, socket server, frontend loaders and pages.
- Record gaps in `MISSING_FEATURES.md`.
- Standardize SRS path: `docs/Plotzo_SRS.pdf`.

## Phase 2 — Core API & UX

1. **Prisma**
   - Add `Role` enum (`BUYER`, `SELLER`) on `User` with default `BUYER`.
   - Fix `SavedPost`: remove erroneous single-field `@unique` constraints; retain `@@unique([userId, postId])`.
   - Optional `TranslationCache` for persisted translation TTL (TTL enforced in application code).

2. **Auth**
   - Register accepts `role` (validated).
   - JWT includes `role`; middleware exposes `req.userId`, `req.userRole`.
   - Support `Authorization: Bearer <token>` and existing httpOnly cookie.
   - Remove dev logging of secrets; hardened cookie attributes in production (`secure` when `NODE_ENV=production`).

3. **Authorization**
   - `requireSeller` for create/update/delete listing routes.
   - Guests: no token → read-only APIs that are public.
   - Buyers: authenticated non-sellers → chats, saves, profile; no listings create.

4. **Posts**
   - Central validation helpers (mandatory strings, enums, ints, coords, ≥1 image, description length).
   - Duplicate detection: normalized `address` + `city` + optional `title` fuzzy match (`contains`/`equals` strategy documented in code comments).
   - `getPosts`: bathroom filter, area (`postDetail.size`) min/max, `sortBy`, price filters unchanged.
   - Implement `updatePost` with ownership + seller guard.

5. **Translation**
   - `POST /api/translate` calling LibreTranslate-compatible free API (`LIBRETRANSLATE_URL`, optional API key).
   - LRU cache in process + optional Prisma persistence.

6. **ML proxy**
   - `POST /api/ml/predict` forwards sanitized payload to Python service; unify frontend to this endpoint.

7. **Security middleware**
   - `express-rate-limit` (global + stricter auth routes).
   - `helmet()`, JSON body limit, trimmed string validator, Mongo-style sanitizer passthrough (`express-mongo-sanitize`).
   - Remove public `GET /api/users/` or protect (removed from router).

## Phase 3 — AI microservice (`ai-service/`)

- Train `HistGradientBoostingRegressor` (or fallback `RandomForestRegressor`) on `fetch_california_housing`.
- Persist `artifacts/model.joblib`, `artifacts/metrics.json` (MAE, RMSE, R²).
- FastAPI exposes `POST /predict`, `GET /health`.
- Document Pakistan calibration knob `PRICE_SCALE` in README.

## Phase 4 — Frontend

- Nested `RequireAuth` as `<Outlet />` only inside `Layout` to remove duplicate routers.
- `VITE_API_URL` for Axios base URL; replace raw `axios` chat calls where possible.
- Filter: bathrooms, min/max area, wired `sortBy` defaults.
- `LanguageSwitcher` + description translation panel on listing detail page.
- Price prediction widget: loading, error, predicted vs listing price bars.
- `DeleteListingModal` for owners on profile cards (`Card`/`List`).
- Seller gate on `/add` with friendly message or redirect for buyers.
- Legal routes: `/privacy`, `/terms`, `/disclaimer`.
- Fix `Login` alert leak, navbar mobile auth links.

## Phase 5 — Cleanup & docs

- Add `FINAL_FEATURES_LIST.md`, root `README.md`, `INSTALLATION_GUIDE.md`, `API_DOCUMENTATION.md`, `AI_MODEL_DOCUMENTATION.md`.
- Lint targeted files where changes touch them.

## Rollout checklist

1. `cd api && npx prisma generate && npx prisma db push`
2. `cd ai-service && python -m venv .venv && pip install -r requirements.txt && python train_model.py && uvicorn app.main:app --port 8989`
3. Set `AI_SERVICE_URL`, `DATABASE_URL`, `JWT_SECRET_KEY`, LibreTranslate vars in `.env`
4. `cd frontend && npm run dev`
