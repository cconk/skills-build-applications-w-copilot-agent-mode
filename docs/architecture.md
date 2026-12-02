# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Implement last, since the frontend tests mock `fetch` and are independent of the backend. Build the shared API client in `src/api`, then the four page components, each handling three states: loading (`role="status"`), data/empty state, and API failure (`role="alert"`). Keep components presentation-only; all HTTP calls go through the API client using relative `/api` paths so the Vite proxy handles routing.
- Logic tier decision: Implement after the data tier, one capability per test-driven loop in order of dependency: teams → activities → leaderboard → workout suggestions. Keep routes thin (request parsing, status codes) and put business rules in `src/services`. Validate IDs before Mongoose queries so malformed input returns deliberate 4xx responses, never a 500 from a cast error.
- Data tier decision: Implement first, since API tests and seed data depend on the schemas. Add required fields and validation to the four Mongoose models (User, Team, Activity, Workout) so `validateSync()` reports missing fields, then align `src/scripts/seed.ts`. Verify with `npm run test:data` before moving to the logic tier.
- Activity tracking approach: `POST /api/activities` validates that `userId` and `teamId` are well-formed ObjectIds referencing existing documents (4xx otherwise), then stores `user`, `team`, `type`, and `minutes` with computed `points` and `occurredAt`. `GET /api/activities` lists stored activities.
- Team management approach: `POST /api/teams` creates a team preserving submitted `name` and `mascot`, rejecting a missing name with `400`. `GET /api/teams` lists teams with their members.
- Leaderboard approach: `GET /api/leaderboard` aggregates activity points per team (sum of `points`), sorts highest first, and maps to `{ teamName, totalPoints, rank }` with a 1-based rank.
- Workout suggestions approach: `GET /api/workouts/suggestions/:userEmail` looks up the seeded user by email (deliberate 4xx such as `404` when absent), derives the dominant focus from the user's goal and recent activity types, and returns workouts with the matching `focus` first plus a `reason` explaining the match.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
- API command: `npm run test:api --prefix octofit-tracker/backend`
- Frontend command: `npm test --prefix octofit-tracker/frontend`
- Backend build command: `npm run build --prefix octofit-tracker/backend`
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
