# EchoRoute Frontend

Web client for **EchoRoute**, an application for registering client visits in the field and mapping clients. Delivery staff scan a client's QR or barcode from their phone, the app captures the GPS position, and the backend validates the visit. Administrators and operators review the data in tables, filters, maps and dashboards.

The API lives in the [EchoRoute_BackEnd](https://github.com/ErickMontesDK/EchoRoute_BackEnd) repository. EchoRoute is used in production by a distribution company.

**Live demo:** [echoroute-wine.vercel.app](https://echoroute-wine.vercel.app/) (read only). Log in as `admin` / `echo1234` for the admin view, or `deliverer` / `echo1234` for the delivery view.

## About the project

Small distribution businesses often track visits and deliveries with traditional methods. That makes the data hard to verify, slows down reports and forces supervisors to call drivers just to get basic information. The tools that solve this are usually only affordable for large companies. EchoRoute is a centralized, scalable and easy to use alternative: visits are recorded in seconds with a scannable client code, the time and GPS position are captured automatically, and the backend checks that the record is consistent.

User stories:

* **Delivery staff:** I want to register a completed visit quickly so I can continue my route without delays.
* **Operator:** I want to view, analyze and verify visit records with maps and tables so I can find clients that need attention.
* **Administrator:** I want to manage staff and basic operational settings so everyone has the access they need.
* **Company:** I want visit records to be reliable and verifiable so the information can be trusted without manual follow ups.

### Architecture

EchoRoute uses a layered architecture:

1. **Presentation layer (this repository):** a single React application whose screens and actions change with the user's role.
2. **Application layer:** the Django REST Framework API, which owns authentication, role checks, visit validation and exports. All validation runs on the server so users can not manipulate data from the client.
3. **Data layer:** PostgreSQL, with soft deletes to preserve history.
4. **External services:** OpenStreetMap tiles, used only to draw maps.

## Table of contents

1. [About the project](#about-the-project)
2. [Features](#features)
2. [Tech stack](#tech-stack)
3. [Project structure](#project-structure)
4. [Getting started](#getting-started)
5. [Environment variables](#environment-variables)
6. [How the frontend talks to the API](#how-the-frontend-talks-to-the-api)
7. [Routes and roles](#routes-and-roles)
8. [Key flows](#key-flows)
9. [Scripts](#scripts)
10. [Deployment](#deployment)

## Features

**Delivery users**

* Personal home with today's counters and recent activity.
* Register a visit by scanning a client's QR or barcode with the camera, or by typing the code.
* The visit is stamped with the device location and time, then validated by the backend.
* Register a new client, with a code availability check and location capture.
* Camera and location permission checks with clear instructions when they are blocked.

**Administrators and operators**

* Dashboard with today's visits, productivity, validity and active deliverers.
* Visits table with filters (client type, state, municipality, sector, dates, productive, valid), sorting, pagination and Excel export.
* Clients table with the same tools, plus a map view of client locations.
* Edit and soft delete visits and clients.

**Administrators only**

* User management: create, edit, change passwords, soft delete and restore.
* Business configuration: name, logo, time zone, language, distance unit, maximum valid distance and minimum time between visits.
* View and restore soft deleted records.

**General**

* Branding (name and logo) loaded from the business configuration and used for the page title and favicon.
* Automatic token refresh and redirect to login when the session expires.
* Backend wake up screen: it polls the API on start, which helps with hosts that put free instances to sleep.
* Optional demo mode with notices and prefilled access.

## Tech stack

| Area | Technology |
| --- | --- |
| UI | React 19, TypeScript 4.9 |
| Build | Create React App (`react-scripts` 5) |
| Routing | `react-router-dom` 7 |
| Tables | `@tanstack/react-table` 8 |
| HTTP | `axios` with cookie credentials and a refresh interceptor |
| QR and barcode scanning | `@yudiel/react-qr-scanner` |
| Maps | Leaflet (loaded from a CDN in `public/index.html`) with OpenStreetMap tiles |
| Dates | `luxon` |
| Layout and components | Bootstrap 5 (loaded from a CDN in `public/index.html`) |
| Icons | `lucide-react` |
| Tokens | `jwt-decode` |
| Dev proxy | `http-proxy-middleware` |

## Project structure

```
public/                 Static assets and index.html (Leaflet is loaded here)
src/
  App.tsx               Route table
  index.tsx             Entry point
  config.ts             Time zone, 12 hour clock and locale defaults
  setupProxy.js         Dev proxy: /api to REACT_APP_API_URL
  api/
    axiosInstance.ts    Axios client, 401 refresh queue, auth data cleanup
  pages/                login, home
  components/           Shared UI: Layout, Sidebar, ProtectedRoutes, PermissionGate,
                        CodeScanner, RegisterVisit, RegisterClient, MapDisplay,
                        MapPanel, MapConfigPanel, TableDisplay, AdminDashboard,
                        DeliveryHome, Profile, BackendHealthCheck, LoadingScreen,
                        modal, common/inputs (DatePicker, Searchbar, Select)
  features/             One folder per domain, each with api services,
                        components, modals, hooks and mappers
    business/  client_types/  clients/  users/  visits/
  hooks/                useGeolocation, usePaginatedData, usePermissions, useScanner
  utils/                errorHandler, formatDatetime
  styles/               CSS files
vercel.json             Production proxy rewrite
railway.json            Railway deploy settings
```

## Getting started

Requirements: Node.js 18 or newer and npm, plus a running instance of the backend.

```bash
git clone https://github.com/ErickMontesDK/EchoRoute_FrontEnd.git
cd EchoRoute_FrontEnd
npm install
```

Create a `.env` file in the project root:

```
REACT_APP_API_URL=http://localhost:8000
REACT_APP_DEMO_MODE=False
```

Start the development server:

```bash
npm start
```

The app opens at `http://localhost:3000`. The backend must allow that origin (it does by default) and must have a `Business_Config` row and at least one user. See the backend README for the setup.

Camera and geolocation only work on `localhost` or over HTTPS. To test on a phone, serve the app through an HTTPS tunnel.

## Environment variables

| Variable | Description |
| --- | --- |
| `REACT_APP_API_URL` | Base URL of the backend, without `/api` (for example `http://localhost:8000`). Used only by the development proxy. |
| `REACT_APP_DEMO_MODE` | Set to `True` to enable demo behavior (notices instead of writes, login hints). Must match the backend `DEMO_MODE`. |

Environment variables are read at build time. Restart `npm start` after changing them.

## How the frontend talks to the API

All requests go through the axios instance in `src/api/axiosInstance.ts`.

| Environment | Base URL | Resolved by |
| --- | --- | --- |
| Development | `/api` | `src/setupProxy.js` forwards to `REACT_APP_API_URL/api/...` |
| Production | `/backend` | `vercel.json` rewrites to the deployed backend `/api/...` |

Using a relative path keeps the browser on a single origin, so the `Secure`, `SameSite=None` cookies set by the backend are sent without cross site issues.

Authentication is cookie based:

* `withCredentials` is enabled on every request, and the frontend never reads or stores tokens.
* On a `401` the interceptor calls `/auth/refresh/` once, queues any other requests that fail meanwhile, and retries them when the new cookies arrive.
* If the refresh fails, local data is cleared and the user is sent to `/login`.
* Server error messages (`message` or `error`) are copied into `error.message` so the UI can show them directly.

`localStorage` only holds display data: `role`, `name`, `user_id`, `username`, `business_name`, `logo_url`, `business_data` and an `in_session` flag. It is refreshed from `/users/me/` every time a protected route loads, and authorization is always decided by the backend.

## Routes and roles

`ProtectedRoutes` checks the current user with `GET /users/me/` and compares the role with the list allowed for each route. Users without access are redirected to `/home`, and unauthenticated users to `/login`.

| Route | Page | Allowed roles |
| --- | --- | --- |
| `/login` | Sign in | Public |
| `/home` | Dashboard (admin dashboard or delivery home depending on the role) | Admin, Operator, Delivery |
| `/profile` | Profile and password change | Admin, Operator, Delivery |
| `/register-visit` | Scan and register a visit | Delivery |
| `/register-client` | Register a new client | Delivery |
| `/visits-data` | Visits table, filters, map and export | Admin, Operator |
| `/clients-data` | Clients table, filters, map and export | Admin, Operator |
| `/users-data` | User management | Admin |
| `/business-data` | Business configuration | Admin |
| `*` | Redirects to `/home` | |

## Key flows

**Register a visit** (`/register-visit`)

1. `PermissionGate` checks camera and location permissions.
2. The device position and time are captured (`useGeolocation`).
3. The user scans the client's code (`useScanner` and `CodeScanner`) or types it. The client is fetched with `GET /clients/code/<code>/`.
4. The user marks whether the visit was productive, adds notes and confirms.
5. The app sends `POST /visits/` with the client, time and coordinates. The backend computes the distance and flags the visit as valid or not.

**Register a client** (`/register-client`)

The form checks the code with `GET /clients/check-code/`, captures coordinates and sends `POST /clients/`. New clients start as prospects until an administrator or operator marks them active.

**Browse data** (`/visits-data`, `/clients-data`)

`usePaginatedData` keeps the filters, sorting and page in sync with the API query string. `TableDisplay` renders the results with TanStack Table, and the same filters are reused for the Excel export and the map panel.

## Scripts

| Command | Description |
| --- | --- |
| `npm start` | Development server on port 3000 with the API proxy. |
| `npm run build` | Production build in `build/`. |
| `npm test` | Test runner (Jest, React Testing Library). |

## Deployment

**Vercel (recommended)**

1. Import the repository. The framework is detected as Create React App.
2. Set `REACT_APP_DEMO_MODE` if needed.
3. `vercel.json` rewrites `/backend/*` to `https://echoroute-backend.onrender.com/api/*`. Change that destination to your own backend URL.
4. Make sure the backend has your Vercel domain in `CORS_ALLOWED_ORIGINS` (or in `FRONTEND_URL`).

**Railway**

`railway.json` uses Nixpacks and runs `npm start`. For a production deployment on a host without rewrites, serve the build behind a reverse proxy that maps `/backend/*` to the API, because the production build expects that path.

**Checklist**

* The backend is reachable over HTTPS and has a `Business_Config` row and an `ADMIN` user.
* The `/backend` proxy points to the correct backend.
* The backend allows the frontend origin for CORS and credentials.
