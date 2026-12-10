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

- Presentation tier decision: Build route-specific React components that use the shared `src/api/client.ts` helper, keep loading state separate from successful data, and render accessible status, empty, and error content.
- Logic tier decision: Keep Express routes responsible for HTTP request/response handling and validation delegation, while `octofitService.ts` owns model queries, input checks, computed fields, aggregation, and workout matching.
- Data tier decision: Enforce required fields and relationships in Mongoose schemas in `src/models`, use ObjectIds for user/team references, and keep stable demo records in `src/scripts/seed.ts` through idempotent upserts.
- Activity tracking approach: Validate and parse `userId`, `teamId`, `type`, and `minutes` in the service; reject malformed IDs and missing references with 4xx responses, then store an activity with `points = minutes` and the current timestamp.
- Team management approach: Require a non-empty team name and mascot at the model/API boundary, default `members` to an empty array, and persist submitted members as ObjectIds.
- Leaderboard approach: Aggregate activities by team and sum `points`, sort descending, include teams with no activities as zero-point entries if desired, and add 1-based ranks before returning the JSON payload.
- Workout suggestions approach: Resolve the URL-decoded email to a seeded user, infer that user's focus from recent activities or `fitnessGoal`, filter or rank workouts by that focus, and include a specific reason in each suggestion; return 404 for an unknown user.

## Test plan

Run the tiers from data upward, correcting the smallest failing contract before moving to the next tier.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - A failure means a Mongoose schema, default, seed fixture, or idempotency behavior does not satisfy the data contract.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - A failure means Express routing or the OctoFit service does not satisfy activity, team, leaderboard, or workout behavior; POST validation failures must be deliberate 4xx responses, not cast errors or 500 responses.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - A failure means a route does not fetch the correct API path or does not render success, loading, empty, or accessible error states.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - A failure means TypeScript types or emitted configuration need correction before the backend is considered complete.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - A failure means React/TypeScript or Vite production compilation needs correction before the frontend is considered complete.
