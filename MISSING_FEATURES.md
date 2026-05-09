# Plotzo — Missing Features vs SRS (Gap Analysis)

**SRS reference:** [docs/Plotzo_SRS.pdf](docs/Plotzo_SRS.pdf) (exported from Plotzo SRS Document Final).  
**Note:** The source PDF uses compressed streams; structured requirements were interpreted from the SRS title and your implementation brief, validated against this repository.

## Stack Clarification

| SRS / brief | Implemented before this work |
|-------------|-------------------------------|
| MERN | **MongoDB + Prisma + Express + React + Vite** (not mongoose directly; Prisma MongoDB connector) |

## Previously Missing or Incomplete

1. **Live translation**
   - No multi-language UI or server-side translation of listings.
   - No caching layer for translations.

2. **AI price prediction**
   - Frontend called a hard-coded `localhost:8900` service directly.
   - No integrated backend proxy, loading/error UX, or consistent currency handling.
   - No documented trained model with metrics (MAE, RMSE, R²).

3. **Property listing validation**
   - No strict server-side validation of required fields.
   - No “at least one image” enforcement.
   - No duplicate listing guard.
   - `updatePost` was a stub (empty handler).

4. **Role-based access**
   - JWT carried `isAdmin` only (unused for listings).
   - No **Guest / Buyer / Seller** distinctions on APIs (e.g., only sellers listing).

5. **Delete confirmation**
   - No modal before deleting owned listings from the UI.

6. **Search & filtering**
   - Missing **bathroom** filter, **area (size)** range, and correct **sort** wiring to the API (`sortBy` in UI did not align with backend defaults).

7. **Favorites**
   - Prisma `SavedPost` incorrectly marked `userId` and `postId` each as `@unique`, which prevents a user saving more than one post and blocks multiple users saving the same post.

8. **Responsive design**
   - Navbar mobile menu pointed sign-in/up to `/` placeholders; uneven spacing on filters/cards.

9. **Legal pages**
   - No Privacy Policy, Disclaimer, or Terms routes.

10. **Security**
    - JWT only from cookie (no `Authorization` bearer support).
    - Verbose cookie/token logging.
    - No rate limiting / helmet / input length limits on API.
    - `GET /api/users/` exposed all users without authorization.

11. **Routing / UX bugs**
    - Duplicate `/profile` routes under both `Layout` and `RequireAuth`.
    - `SingleListingPage` referenced `setIsHovered` without defining state (runtime error).
    - `newPostPage` error handler used `setError(error)` instead of API error text.
    - `Login` showed credentials in `alert()` (security risk).

12. **Admin / integrations**
    - No central env-based API URL on the frontend (`localhost` baked in everywhere).

---

## Implemented in This Effort

See **IMPLEMENTATION_PLAN.md**, **FINAL_FEATURES_LIST.md** (after completion), and the root **README.md** for the authoritative list of deliverables including:

- Translation API with in-memory LRU cache (+ optional persistence model).
- Python FastAPI AI microservice trained on sklearn California housing data with heuristic mapping toward listing fields + Pakistan calibration notes.
- Node proxy `/api/ml/predict` (+ env `AI_SERVICE_URL`).
- Listing validation, duplicate detection, favorites schema fix, roles, legal pages, rate limits, sanitized inputs, and router/layout cleanup.
