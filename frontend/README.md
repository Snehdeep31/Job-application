# Frontend — Job Application Portal

This directory contains the React single-page application for the Job Application Portal.

## Technology stack

- React 19
- Vite 7
- JavaScript (ES modules)
- React Router 7
- Axios
- Redux Toolkit and React Redux
- Tailwind CSS 4
- Lucide React
- Font Awesome
- React Toastify

## Project structure

```text
frontend/job-portal-ui/
├── public/                 # Static assets and company logos
├── src/
│   ├── components/         # Shared layout, navigation, protected routes, UI
│   ├── config/             # API URL, endpoints, HTTP client configuration
│   ├── context/            # Authentication, job, and theme state
│   ├── contexts/           # Company and job-data state
│   ├── data/               # Local/mock data
│   ├── pages/              # Public, job-seeker, employer, and admin pages
│   ├── services/            # API service modules
│   ├── App.jsx              # Application routes and providers
│   └── main.jsx             # React entry point
├── package.json
└── vite.config.js
```

## Prerequisites

- Node.js (current LTS recommended)
- npm
- The Spring Boot backend, if you want to use API-backed functionality

## Install and run

From this directory:

```bash
npm install
npm run dev
```

Vite prints the local development URL in the terminal. The usual default is `http://localhost:5173`.

## Environment configuration

The API base URL is configured in `src/config/api.js`.

Create `.env.local` in this directory to override the default:

```dotenv
VITE_API_BASE_URL=http://localhost:8080/api
```

Restart the Vite development server after changing environment variables. Only variables prefixed with `VITE_` are exposed to frontend code; never put private credentials or server-side secrets in these variables.

## Available scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the production frontend into `dist/` |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build locally |

## Application routes

The route configuration is in `src/App.jsx`.

### Public routes

- `/` — home
- `/jobs` — job listings
- `/jobs/:id` — job details
- `/companies` — company directory
- `/companies/:id` — company details
- `/login` — login
- `/register` — registration
- `/contact` — contact page

### Job-seeker routes

These routes are protected for `ROLE_JOB_SEEKER`:

- `/profile`
- `/applied-jobs`
- `/saved-jobs`

### Employer routes

These routes are protected for `ROLE_EMPLOYER`:

- `/post-job`
- `/employer/jobs`
- `/job-applicants/:jobId`

### Admin routes

These routes are protected for `ROLE_ADMIN`:

- `/admin`
- `/admin/companies`
- `/admin/employers`
- `/admin/contact-messages`

## API integration

- API URL and endpoint constants are centralized in `src/config/api.js`.
- Shared HTTP behavior is implemented in `src/config/httpClient.js`.
- API calls are organized in `src/services/`.
- Authentication and other application state are managed by context providers.

The frontend's endpoint configuration includes authentication, companies, contacts, profile, employer jobs, saved jobs, and job applications. Confirm the corresponding backend controller exists and supports the same HTTP method, URL, authorization rule, and request/response shape before relying on a workflow. See [backend documentation](../backend/README.md) for the backend endpoints currently present in source.

## Production build

```bash
npm run lint
npm run build
npm run preview
```

Vite writes the optimized static output to `dist/`. Deploy that directory to a static web host or serve it through an appropriate web server. Configure the production API URL at build time using `VITE_API_BASE_URL`.

## Development notes

- Keep API paths in the central API configuration rather than scattering hard-coded URLs through components.
- Keep request logic in service modules.
- Protect role-specific routes with the shared `ProtectedRoute` component.
- Do not store secrets in frontend environment variables.
- Keep local/mock data clearly separated from API-backed data.
- Run lint and production build checks before submitting changes.
