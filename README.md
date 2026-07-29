# WorkForce360 Interview Master Guide

This document is designed for interview prep.
It is grounded in your actual codebase and clearly separates:
- **Implemented in this repository**
- **External system behavior (inferred, not owned by this codebase)**

---

## 0) Truth-First Framing You Should Use in Interviews

Before deep-diving, say this:

> "WorkForce360 is a frontend-heavy React SPA with route protection and session-based client auth. It integrates with a third-party employee API endpoint. I own the full frontend architecture and user experience. The backend/data source is external, so I describe it as an integration boundary and call out assumptions when discussing server-side internals."

This makes you sound senior and credible.

---

## 1) Project Overview

### What problem does this project solve?
WorkForce360 solves the problem of fragmented employee visibility. It gives users a single dashboard to:
- Authenticate into the app
- View employee records
- Search/filter employee data quickly
- Compare salaries visually
- View location distribution on a map
- Capture and download employee photos from the browser camera

### Who is the target user?
- HR coordinators
- Team leads
- Operations managers
- Recruiters needing quick employee lookup and basic people analytics

### Core value proposition
- Fast, single-page workflow for employee browsing + analytics
- Low friction UX with protected routes, persistent session (within tab/session), and responsive UI
- Multiple data views from one dataset: list, chart, map, and person detail

### 30-second elevator pitch

"I built WorkForce360, a React single-page employee management dashboard deployed on Vercel. Users log in, fetch employee data from a REST endpoint, search across records, analyze salaries in a chart, and visualize employee cities on an interactive Leaflet map. From each employee profile, users can open the device camera, capture a photo, and download it. The app uses route guards, sessionStorage-based auth persistence, reusable parsing utilities for inconsistent API shapes, and robust loading/error states to keep the experience reliable."

---

## 2) Complete Application Flow (Most Important)

## 2.1 First Browser Load: Network and Rendering Path

### Step-by-step (browser to first paint)
1. User enters URL (for example Vercel domain).
2. DNS resolves domain to Vercel edge.
3. Browser sends HTTPS request to Vercel.
4. Vercel serves static assets from build output directory.
5. Because this is an SPA, rewrites route all paths to index.html.
6. Browser downloads index.html.
7. index.html loads module script /src/index.jsx in dev, bundled asset in production build.
8. React bootstraps with ReactDOM.createRoot and renders App inside StrictMode.
9. BrowserRouter reads current URL.
10. AuthProvider initializes isAuthenticated from sessionStorage key wf360_auth.
11. Route matching happens:
   - /login renders Login directly
   - protected routes render through ProtectedRoute
12. Initial UI is painted.

### SSR/CSR/Hydration
- Rendering model: **CSR only** (Client-Side Rendering)
- SSR: **No**
- Hydration: **No**, because server is not pre-rendering React HTML

### What user sees first and why
- If unauthenticated: login screen
- If authenticated and on login route: redirected to list
- If hitting any protected URL unauthenticated: redirected to login

This behavior comes from ProtectedRoute + AuthContext session state.

---

## 2.2 User Journey: Login -> Employee Data -> Details -> Camera -> Photo -> Logout

## A) Login Action

### Frontend flow
1. User types username and password on Login page.
2. Local state updates:
   - username
   - password
   - showPassword toggle controls input type
3. On submit:
   - preventDefault
   - validate non-empty fields
   - set isLoading true
   - wait 800ms artificial delay for UX smoothness
   - call login(username, password) from AuthContext
4. AuthContext checks hard-coded credentials:
   - username must equal testuser
   - password must equal Test123
5. On success:
   - set isAuthenticated true
   - sessionStorage.setItem("wf360_auth", "true")
   - navigate to /list with replace
6. On failure:
   - set error banner message

### HTTP/API call
- **None** for login in current implementation
- Auth is local client validation only

### What user sees
- Loading spinner in button while waiting
- On failure: inline error banner
- On success: redirected to Employee List

### Re-render triggers
- username/password changes
- isLoading toggles
- error set/cleared
- isAuthenticated state change in context

---

## B) Employee List Initial Fetch

### Frontend flow
1. List mounts.
2. useEffect triggers fetchEmployees once.
3. loading set true, error cleared.
4. POST request sent to external endpoint.
5. Response parsed as JSON.
6. parseEmployees normalizes shape into consistent objects.
7. employees + filteredEmployees state updated.
8. loading false.
9. UI re-renders with employee cards.

### HTTP request details
- Method: POST
- Endpoint: https://backend.jotish.in/backend_dev/gettabledata.php
- Headers:
  - Content-Type: application/json
- Body:

```json
{
  "username": "test",
  "password": "123456"
}
```

### Response shape (observed expectation)
Expected raw shape can be any of:
1. { TABLE_DATA: { data: [ [name, position, city, id, date, salary], ... ] } }
2. { data: [...] }
3. direct array

Then parseEmployees maps arrays to:

```json
{
  "id": "...",
  "name": "...",
  "position": "...",
  "city": "...",
  "empId": "...",
  "startDate": "...",
  "salary": "..."
}
```

### Backend middleware/auth/database
- Not present in this repository.
- Integration boundary is a third-party PHP endpoint.

### What user sees
- Initially LoadingSpinner with message
- On success: responsive employee cards
- On failure: error state with Try Again button calling fetchEmployees again

---

## C) Search Action in List

### Frontend flow
1. User types in search input.
2. searchTerm state updates on each keystroke.
3. useEffect on [searchTerm, employees] runs.
4. If empty search, reset filteredEmployees = employees.
5. Else:
   - lowercase term
   - for each employee, check Object.values(emp)
   - keep matches where any value contains term substring
6. Re-render with filtered cards and updated count.

### HTTP/API call
- None
- Entirely client-side filtering

### What user sees
- Instant filtering effect
- Empty-state panel if no matches

### Re-render triggers
- searchTerm state
- filteredEmployees state

---

## D) Employee Card Click -> Details Page

### Frontend flow
1. User clicks employee card.
2. navigate to /details/:id
3. employee object is passed via router location state.
4. Details reads location.state?.employee.
5. If missing (deep link or refresh): show fallback no-data view.
6. If present: render profile fields and camera controls.

### HTTP/API call
- None during navigation to details

### What user sees
- Detailed employee profile card
- Camera capture section

### Important edge behavior
- Refreshing details route loses location state.
- App gracefully handles by showing "No Employee Data" and back button.

---

## E) Open Camera + Capture Photo

### Frontend flow
1. User clicks Open Camera.
2. startCamera calls navigator.mediaDevices.getUserMedia with constraints:
   - facingMode user
   - ideal 640x480
   - no audio
3. On success:
   - media stream saved in state
   - cameraActive true
   - video element srcObject attached
4. On failure:
   - NotAllowedError => permission denied message
   - NotFoundError => no camera found message
   - else generic camera error
5. User clicks shutter button.
6. capturePhoto draws video frame to hidden canvas.
7. canvas.toDataURL("image/png") creates base64 image.
8. stopCamera stops all tracks and disables camera view.
9. navigate to /photo with router state { photo, employee }.

### HTTP/API call
- None
- Camera processing is browser-local

### What user sees
- Live camera preview
- On capture: photo result page with success indicator and image

---

## F) Photo Result Actions

### Frontend flow
1. PhotoResult reads location.state photo + employee.
2. If photo missing (refresh/deep link), show no-photo fallback.
3. Download action:
   - create temporary anchor
   - set href to base64 image data URL
   - trigger click
   - download PNG named from employee name
4. Retake/Back actions navigate to details route with employee state if available.

### HTTP/API call
- None

### What user sees
- Captured photo preview
- metadata rows (subject, timestamp, format)
- action buttons for download/retake/back

---

## G) Map View Action

### Frontend flow
1. MapView mounts, fetches same employee endpoint.
2. parseEmployees normalizes dataset.
3. useMemo groups employees by city key.
4. Coordinates assigned by:
   - exact match dictionary for many cities
   - partial string match fallback
   - deterministic hash-based coordinate fallback
5. React-Leaflet renders map + marker per city group.
6. Popup shows city, employee count, names, and salaries.

### HTTP request
Same POST endpoint and body as list.

### What user sees
- World map with grouped city pins
- Interactive popup per city

---

## H) Bar Graph Action

### Frontend flow
1. BarGraph mounts, fetches same endpoint.
2. parseEmployees returns list.
3. first 10 employees extracted.
4. parseSalaryNumber converts salary text to numeric.
5. Chart data computed with truncated names and fullName.
6. Summary stats computed:
   - count
   - max salary
   - average salary
7. Recharts BarChart renders gradient bars + custom tooltip.

### HTTP request
Same POST endpoint and body as list.

### What user sees
- KPI cards and interactive salary chart

---

## I) Logout Action

### Frontend flow
1. User clicks Logout in Navbar.
2. logout() from AuthContext:
   - setIsAuthenticated(false)
   - sessionStorage.removeItem("wf360_auth")
3. navigate('/login', { replace: true })
4. Protected routes now block access until re-login.

### HTTP/API call
- None

### User-visible effect
- Immediate redirect to login
- Back button should not reopen protected route because auth state is false and route guard redirects.

---

## 2.3 State Management Flow

### Where state lives
- Global auth state: AuthContext (isAuthenticated, login, logout)
- Page-local UI/data state:
  - Login: username, password, showPassword, error, isLoading
  - List: employees, filteredEmployees, searchTerm, loading, error
  - BarGraph: chartData, loading, error, activeIndex
  - MapView: employees, loading, error
  - Details: cameraActive, cameraError, stream
- Transient navigation state:
  - employee object passed from List to Details
  - photo + employee passed from Details to PhotoResult

### Data movement
- API data fetched in page components
- normalize via utility functions
- props are minimal because pages are route-level
- AuthContext provides auth methods via React context

### Re-render triggers
- Any setState call
- Context updates (auth)
- route changes via react-router
- derived computations from state dependencies (useEffect/useMemo)

---

## 2.4 Error Flow

### API failure
- Caught in try/catch on List/BarGraph/MapView
- error state set to friendly message
- loading stopped in finally
- UI shows error pane instead of content

### Database down / backend unavailable (external)
- From frontend perspective: fetch fails or non-2xx
- List page supports retry button
- BarGraph/Map show error text but no retry button currently

### Camera errors
- Permission denied: explicit guidance message
- No device found: specific message
- Other browser/device errors: generic details

### Error handling layers
- Frontend layer: try/catch and conditional rendering
- Backend layer: unknown (external)
- Logging:
  - No explicit client telemetry integration in repo (no Sentry/Datadog)

---

## 2.5 Background / Async Flow

- No queues, workers, cron jobs, webhooks, or scheduled jobs in this repo.
- Async behavior is request/response fetch calls + camera media stream APIs.
- Long-running stream is camera MediaStream while active, explicitly stopped on cancel/capture.

---

## 3) Full Architecture & System Design

```mermaid
flowchart LR
  U[User Browser] -->|HTTPS| V[Vercel Static Hosting]
  V -->|Serves index.html + JS/CSS assets| SPA[React SPA - Vite Build]
  SPA -->|POST JSON| API[External PHP Endpoint\nbackend.jotish.in/gettabledata.php]
  API -->|JSON payload| SPA
  SPA -->|Render| U
  SPA -->|Session flag| SS[sessionStorage]
  SPA -->|Camera access| CAM[navigator.mediaDevices]
```

### Layers and why they exist
- Presentation layer (React components): user interaction and UI rendering
- Routing layer (react-router-dom): page navigation without full reload
- Auth guard layer (AuthContext + ProtectedRoute): gate protected paths
- Data normalization layer (employeeUtils): handle inconsistent API payload formats
- Visualization layer (Recharts, Leaflet): transform raw data into chart/map insights
- External data layer (third-party API): source of employee records

### Patterns in use
- SPA monolith frontend
- Component-based architecture
- Context for global auth state
- Guarded routes pattern
- REST integration (single external endpoint)

### Typical action data flow example (List load)
1. Route /list matched
2. List mounted
3. fetch -> external endpoint
4. JSON -> parseEmployees
5. setState
6. React reconciliation
7. card UI render

---

## 4) Tech Stack Deep Dive

## React 18
- Why chosen: component model, hooks, strong ecosystem
- Solves: dynamic UI and stateful interactions
- Tradeoffs: client bundle size, CSR SEO limitations
- If rebuilding: evaluate React Query for server-state caching and retries

## React Router v6
- Why: modern declarative routing, nested protection patterns
- Solves: client navigation and protected routes
- Tradeoffs: route-state is ephemeral on refresh
- Rebuild change: persist key detail payloads in URL or cached store

## Vite
- Why: fast dev startup and HMR
- Solves: fast iteration and optimized build output
- Tradeoffs: CSR default means no SSR out of box
- Rebuild change: maybe Next.js if SSR/SEO needed

## Recharts
- Why: straightforward React charting API
- Solves: salary comparison visualization quickly
- Tradeoffs: customization complexity for advanced enterprise charts
- Rebuild change: keep or evaluate ECharts for large datasets

## Leaflet + React-Leaflet
- Why: open-source map rendering and popup interaction
- Solves: geospatial employee grouping and visualization
- Tradeoffs: coordinate accuracy depends on data quality/geocoder strategy
- Rebuild change: use true geocoding service and clustering for scale

## react-icons
- Why: lightweight icon composition
- Solves: quick visual clarity
- Tradeoffs: potential bundle growth if imports are not selective
- Rebuild change: continue selective icon imports

## Vercel
- Why: easy static deployment + SPA rewrites
- Solves: hosting/CDN + simple CI from git push
- Tradeoffs: backend still external and outside deployment control
- Rebuild change: deploy owned API alongside frontend

---

## 5) Core Features Build Flow

## Feature 1: Auth + Route Protection
1. Built AuthContext with context provider and custom hook.
2. Added sessionStorage persistence key wf360_auth.
3. Added ProtectedRoute wrapper around non-login routes.
4. Added logout action in Navbar.

Tricky decision:
- Choosing sessionStorage over localStorage to avoid long-lived auth persistence.

Edge cases handled:
- Direct access to protected URL when logged out.
- Already logged-in user opening /login gets redirected.

## Feature 2: Employee Directory + Search
1. Implemented fetchEmployees with loading/error handling.
2. Added parseEmployees utility for flexible API shape.
3. Added client-side full-object search filter.
4. Added error + retry UI.

Tricky decision:
- Defensive parsing because API can return nested arrays/objects.

Edge cases:
- empty search
- missing fields
- non-2xx response

## Feature 3: Salary Analytics Chart
1. Fetch + normalize employee data.
2. Transform top 10 and numeric salary parsing.
3. Render responsive bar chart with gradients and tooltip.
4. Add KPI cards for count/highest/average.

Tricky decision:
- Salary normalization from potentially formatted strings.

Edge cases:
- invalid salary -> parse to 0
- empty dataset -> safe max/avg defaults

## Feature 4: Location Map
1. Fetch employees.
2. Group employees by normalized city key.
3. Resolve coordinates via dictionary/partial/hash fallback.
4. Render markers and popup detail list.

Tricky decision:
- Handling unknown cities without geocoding API by deterministic fallback.

Edge cases:
- missing city skipped
- unknown city still mapped consistently

## Feature 5: Camera Capture + Download
1. Start camera with browser media API.
2. Display live video in Details page.
3. Capture frame to hidden canvas.
4. Convert to PNG data URL.
5. Navigate to result page and enable download.

Tricky decision:
- Managing media stream lifecycle to avoid leaking camera tracks.

Edge cases:
- permission denied
- no camera device
- refreshing photo route (missing state)

Hardest part and solution:
- Integrating browser camera reliably across contexts.
- Solution: targeted error messaging + explicit stream stop + state-based fallback pages.

---

## 6) Auth Flow (Minute Detail)

Important: This project currently uses **frontend-only credential validation** and is not production-grade auth.

## Registration
- Not implemented.

## Login
1. User enters credentials.
2. AuthContext login compares against hard-coded values.
3. If valid, set auth state true and persist wf360_auth in sessionStorage.
4. User redirected to protected content.

Stored data:
- sessionStorage key: wf360_auth = "true"
- No token, no refresh token, no server session ID.

## Authenticated requests
- External employee API calls do not include bearer token from this app.
- Request auth for that API is a static JSON username/password in body.

## Logout
1. Remove sessionStorage auth key.
2. Flip auth state false.
3. Navigate to login and protected routes reject access.

## Authorization roles/permissions
- Not implemented.
- Single auth boolean only.

## Security protections currently present
- Basic route gating UX (not real security boundary)
- Browser default XSS escaping in React rendering

## Security gaps (important to discuss honestly)
- Hard-coded credentials in frontend source
- No password hashing because no real backend login
- No JWT/session token integrity
- No CSRF strategy needed only because no sensitive cookie-based server session in this app
- No brute-force protection
- No rate limiting owned by this repo

## Production-grade auth redesign (what to say)
- Move auth to backend
- Hash passwords with bcrypt/argon2
- Issue short-lived JWT access + refresh token rotation
- Store refresh token in HttpOnly secure sameSite cookie
- Add RBAC claims and route/resource-level authorization
- Add login rate limiting + account lockout thresholds

---

## 7) Database Design

Truth: no database schema is present in this repository because data source is external.

For interviews, use a clear "current vs proposed" model.

## Current in-repo status
- DB: Not owned
- Queries: Not visible
- Schema: Not visible

## Proposed SQL schema for production evolution

### employees
- id UUID PK
- employee_code VARCHAR(50) UNIQUE NOT NULL
- full_name VARCHAR(120) NOT NULL
- email VARCHAR(160) UNIQUE
- phone VARCHAR(30)
- city VARCHAR(120)
- department_id UUID FK -> departments.id
- role_id UUID FK -> roles.id
- salary NUMERIC(12,2)
- start_date DATE
- created_at TIMESTAMP
- updated_at TIMESTAMP

### departments
- id UUID PK
- name VARCHAR(100) UNIQUE NOT NULL

### roles
- id UUID PK
- name VARCHAR(100) UNIQUE NOT NULL

### users
- id UUID PK
- username VARCHAR(80) UNIQUE NOT NULL
- password_hash TEXT NOT NULL
- employee_id UUID FK -> employees.id NULL
- is_active BOOLEAN DEFAULT true
- created_at TIMESTAMP

### user_roles (if many-to-many auth roles)
- user_id UUID FK -> users.id
- role_id UUID FK -> roles.id
- PRIMARY KEY (user_id, role_id)

### employee_photos
- id UUID PK
- employee_id UUID FK -> employees.id
- storage_url TEXT NOT NULL
- captured_at TIMESTAMP
- captured_by UUID FK -> users.id

## Relationships
- departments 1 -> many employees
- roles 1 -> many employees (org role)
- users many -> many roles via user_roles (access role)
- employees 1 -> many employee_photos

## Why SQL for this use case
- Structured entity relationships
- Strong consistency and constraints
- Good fit for analytics queries (salary aggregates, city counts)

## Index strategy
- employees(city)
- employees(department_id)
- employees(salary)
- users(username)
- employee_photos(employee_id, captured_at DESC)

## Example queries

```sql
SELECT id, full_name, city, salary
FROM employees
WHERE lower(full_name) LIKE lower('%john%')
ORDER BY full_name
LIMIT 50;
```

```sql
SELECT city, COUNT(*) AS employee_count
FROM employees
WHERE city IS NOT NULL
GROUP BY city
ORDER BY employee_count DESC;
```

```sql
SELECT full_name, salary
FROM employees
ORDER BY salary DESC
LIMIT 10;
```

```sql
SELECT e.id, e.full_name, d.name AS department, r.name AS role
FROM employees e
LEFT JOIN departments d ON d.id = e.department_id
LEFT JOIN roles r ON r.id = e.role_id
WHERE e.id = $1;
```

```sql
INSERT INTO employee_photos (id, employee_id, storage_url, captured_at, captured_by)
VALUES ($1, $2, $3, NOW(), $4);
```

---

## 8) API Design

## Current implemented API usage in this repo

### Endpoint 1 (external)
- Method: POST
- Path: https://backend.jotish.in/backend_dev/gettabledata.php
- Request:

```json
{
  "username": "test",
  "password": "123456"
}
```

- Response: employee dataset (variable shape normalized by parseEmployees)

## Suggested production API design (if you owned backend)

### Auth
1. POST /api/v1/auth/register
2. POST /api/v1/auth/login
3. POST /api/v1/auth/refresh
4. POST /api/v1/auth/logout

### Employees
1. GET /api/v1/employees?search=&page=&limit=
2. GET /api/v1/employees/:id
3. GET /api/v1/employees/analytics/salaries
4. GET /api/v1/employees/analytics/cities
5. POST /api/v1/employees/:id/photos

### Example responses

```json
{
  "data": [
    {
      "id": "e_123",
      "fullName": "John Carter",
      "city": "London",
      "salary": 120000
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 734
  }
}
```

### Versioning
- Use URI versioning /api/v1
- Add deprecation headers before v2 migrations

### Rate limiting
- Example: 100 requests/min per IP on public endpoints
- Stricter limits on auth endpoints (login/register)
- Return 429 with retry-after

---

## 9) Performance & Scalability

## Current bottlenecks
- Same employee API fetched separately by List, BarGraph, and MapView (duplicate network calls)
- Client-side filtering across full Object.values on each keystroke
- No pagination or virtualization for large datasets
- No caching layer for API responses
- Map rendering may degrade with many markers

## Handling 10x or 100x users
1. Introduce shared server-state cache (React Query/SWR)
2. Backend pagination + filtering query params
3. Debounced search and/or server-side search
4. Virtualized list rendering (react-window)
5. Map marker clustering
6. CDN caching and edge compression
7. Add API gateway with autoscaling backend services

## Existing optimizations
- Loading and error states are explicit
- useMemo used in MapView for city grouping
- Small chart dataset subset (top 10)

## Production-grade checklist
- Observability (logs, metrics, traces)
- Security hardening auth
- Proper backend ownership
- Retry/backoff policy
- Synthetic and uptime monitoring
- Performance budgets and bundle analysis

---

## 10) Testing & Deployment

## Current testing status in repo
- No automated unit/integration/e2e tests found.

## Recommended test strategy
1. Unit:
   - employeeUtils parsing functions
   - auth helper logic
2. Integration:
   - Login flow with mocked auth context
   - List fetch success/error/retry
3. E2E (Playwright/Cypress):
   - login -> list -> details -> camera fallback path -> logout
   - protected route redirect behavior

## CI/CD flow (current + expected)
- Current practical flow:
  1. Push to git
  2. Vercel auto-build
  3. Vercel deploy preview/production
- Desired hardened flow:
  1. install
  2. lint
  3. unit tests
  4. integration tests
  5. build
  6. deploy only on green checks

## Hosting/deployment
- Frontend deployed on Vercel
- Build output: build directory
- SPA rewrites handled in vercel.json and redirects

## Production monitoring recommendations
- Frontend error tracking: Sentry
- RUM metrics: Web Vitals dashboard
- API latency/error dashboards
- Alerting thresholds for 5xx spikes and p95 latency

---

## 11) What You Learned & What You Would Do Differently

### Biggest technical challenges
- Handling inconsistent external API response shapes
- Building graceful camera UX across permission/device constraints
- Managing data continuity when route-state is lost on refresh

### What you would refactor
1. Replace hard-coded frontend auth with backend-issued tokens
2. Centralize data fetching + caching
3. Add persistent deep-link-safe detail loading by ID fetch
4. Add typed contracts (TypeScript + zod)
5. Add comprehensive automated tests

### Missing features to add next
- Real registration/password reset
- Employee edit/create workflows
- Role-based access (admin/manager/viewer)
- Photo upload to cloud storage and history
- Server-side search/pagination/export

---

## 12) Interview Q&A Simulation (20 Hard Questions + Ideal Answers)

## 1. Why did you choose a CSR SPA instead of SSR?
Ideal answer:
"This app is an internal dashboard-style product where SEO is not a key driver, so CSR optimized developer speed and UI interactivity. If SEO or first-contentful paint for public marketing pages mattered, I would split the architecture and use SSR for public pages while keeping dashboard routes client-rendered."

## 2. Walk me through exactly what happens when I open /list while logged out.
Ideal answer:
"Browser requests static assets, React boots, BrowserRouter matches /list, ProtectedRoute reads AuthContext, isAuthenticated is false because wf360_auth is absent, so Navigate redirects to /login with replace and preserves attempted location in state."

## 3. Where is auth persisted and what are the security implications?
Ideal answer:
"Auth is persisted as a boolean in sessionStorage. It improves UX persistence during tab session but is not secure auth. There is no signed token verification. For production, I would move to backend-issued JWT/refresh with HttpOnly cookie storage."

## 4. Why parseEmployees instead of directly consuming API payload?
Ideal answer:
"The API shape is inconsistent across potential formats. parseEmployees normalizes data into a stable object contract so UI components stay simple and resilient. This isolates parsing complexity in one utility layer."

## 5. What happens if the employee API returns 500?
Ideal answer:
"List checks response.ok and throws with status context, catch sets error state, UI shows retry action. BarGraph and MapView also catch and show error text. I would standardize retry across all data pages."

## 6. How does search scale with larger datasets?
Ideal answer:
"Current search is O(n*m) style over object values per keystroke, fine for small-medium datasets. For larger volumes I would debounce input, index searchable fields, and move filtering to paginated server-side queries."

## 7. Explain your map coordinate strategy.
Ideal answer:
"I use known city lookup first, partial match second, and deterministic hash fallback for unknown cities so every city still gets a stable marker even without geocoding. In production I would replace fallback with proper geocoding and cache."

## 8. Why pass employee data via route state? What is the downside?
Ideal answer:
"It avoids refetch and gives snappy transitions. Downside is state loss on refresh/deep link. I mitigated with a no-data fallback view; next step is ID-based fetch on details page to support hard reload."

## 9. How do you avoid camera resource leaks?
Ideal answer:
"When stopping/capturing I iterate stream tracks and call stop, then clear stream state and deactivate camera UI. This prevents camera from staying active in background."

## 10. What is your error-handling philosophy in this app?
Ideal answer:
"Fail visibly and recover quickly. Every async data flow has loading and error states. Errors are displayed in user language with retry where practical. I separate operational errors from permission/device errors in camera flow for precise UX."

## 11. How would you implement true authorization roles?
Ideal answer:
"Backend would issue role claims (for example admin/manager/viewer) in access token. Frontend uses claims for UX gating, backend enforces policy for actual security at endpoint/resource layer."

## 12. Why not use Redux?
Ideal answer:
"State scope is modest and naturally localized per page, while auth is simple global state handled by Context. Redux would add boilerplate without clear payoff yet. I would reconsider if cross-page state complexity grows."

## 13. Your API is slow today. How do you debug?
Ideal answer:
"I’d instrument timing at browser and API layers, inspect network waterfall, compare DNS/TLS/TTFB/content-download, add backend tracing, inspect slow DB queries, and verify payload size. Then fix highest p95 contributor first."

## 14. How would you reduce duplicate API calls across pages?
Ideal answer:
"Introduce a centralized query client with cache keys and stale-time settings. List/Map/BarGraph would reuse cached employee data and background-refresh only when stale."

## 15. What tradeoffs did sessionStorage give you over localStorage?
Ideal answer:
"sessionStorage limits persistence to current tab session, which is better for shared devices. localStorage survives browser restarts but increases exposure window. Neither is ideal for sensitive auth tokens."

## 16. How do you handle inconsistent salary formats?
Ideal answer:
"parseSalaryNumber strips non-numeric characters and parses float with fallback to 0. formatSalary handles display formatting and gracefully returns original value when parsing fails."

## 17. How would you make this WCAG-accessible?
Ideal answer:
"Add stronger keyboard focus management, semantic landmarks, aria-live regions for async errors, color contrast audits, and ensure icon-only controls have labels and proper hit targets."

## 18. What if backend is unavailable but user is logged in?
Ideal answer:
"User remains authenticated locally and can navigate protected routes, but data pages show fetch errors. I’d add global offline banner and resilient retry/backoff strategy."

## 19. Why choose Leaflet over Google Maps?
Ideal answer:
"Leaflet is open-source, lightweight, and sufficient for this use case without API billing dependencies. If advanced geospatial services were needed, I’d evaluate managed map platforms."

## 20. If you had one week to productionize this, what would you do first?
Ideal answer:
"Priority order: real backend auth, API ownership/contracts, test coverage, observability, and data fetching/cache architecture. That sequence closes security risk first, then reliability and scale."

---

## 13) Additional Follow-up Questions and Answers

## F1. How does React StrictMode affect this app in development?
Answer:
"StrictMode may intentionally double-invoke some lifecycle paths in dev to surface side-effect bugs. It does not happen in production build."

## F2. Why do you use replace: true during key navigations?
Answer:
"It reduces undesirable back-navigation loops, especially around login/logout and redirects."

## F3. How would you prevent stale route-state bugs?
Answer:
"Use route params as source of truth and fetch by ID; route-state becomes optional optimization only."

## F4. How would you secure the external API credentials currently in frontend body?
Answer:
"Move that call server-side. Frontend should never expose upstream service credentials."

## F5. What is your plan for API contract stability?
Answer:
"Define versioned OpenAPI schema, validate responses, and add contract tests between frontend and backend."

## F6. How would you make map data geographically accurate?
Answer:
"Use geocoding service to store canonical lat/lng in DB, with periodic normalization and cache."

## F7. What memory/performance issue can base64 photos create?
Answer:
"Large base64 strings in route-state can increase memory usage and slow navigation; production should upload blobs to object storage and store URL references."

## F8. How do you handle browser camera incompatibility?
Answer:
"Feature-detect mediaDevices and show fallback UX with upload-from-file option."

## F9. How would you test camera capture in CI?
Answer:
"Use Playwright with mocked media stream or test adapter stubs; validate state transitions and generated image flow."

## F10. What metrics would you track post-launch?
Answer:
"Login success rate, API p95 latency, fetch error rate, map render time, chart render time, and user drop-off by route."

## F11. How do you guard against over-fetching on route switches?
Answer:
"Central query cache with deduplication and stale-time prevents repeated requests on quick route transitions."

## F12. Why keep parsing helpers separate from components?
Answer:
"It improves testability and keeps presentation components focused on rendering logic."

## F13. How would you handle localization for currency/time display?
Answer:
"Use Intl APIs with user locale preference and store locale settings centrally."

## F14. How would you support very large organizations?
Answer:
"Introduce backend pagination, filtering indexes, tenant partitioning if multi-tenant, and read replicas for analytics queries."

## F15. What is one concrete bug risk in current code?
Answer:
"BarGraph does not check response.ok before JSON parse, so non-JSON error payloads can throw less clear errors; unify fetch handling utility."

---

## 14) Rapid Fire Summary You Can Memorize

- Architecture: React SPA on Vercel, external REST API integration.
- Auth: Context + sessionStorage boolean + ProtectedRoute.
- Data: fetched from one external endpoint, normalized in utility layer.
- Core views: list/search, salary chart, city map, employee details, camera photo capture.
- Reliability: loading/error states and retries (list).
- Key limitations: no owned backend auth, no automated tests, duplicate fetches, route-state refresh loss.
- Production plan: secure backend auth, cached server-state management, typed contracts, test suite, observability.

---

## 15) Interview Delivery Tips

1. Lead with ownership boundaries confidently.
2. Explain exact runtime flow in sequence, not just components.
3. Name tradeoffs before interviewer points them out.
4. Pair every limitation with a concrete remediation plan.
5. Use metrics language (latency, error rate, p95, scale factors).

---

If you want, I can also generate:
- a condensed 2-page "last-minute revision" sheet
- a mock whiteboard script for architecture round
- a "defend your tradeoffs" script for cross-examination rounds
