# SpaceSync

**SpaceSync** is a Persian, RTL web application for discovering and managing shared spaces such as study halls and sports facilities. It helps users check live capacity before travelling, view seat availability, and access booking and QR-based attendance workflows. Facility managers can monitor occupancy and queue information from a dashboard.

> **Project status:** The current repository contains the Next.js frontend prototype. API functions are prepared for integration, but the application currently runs with mock data by default; a production backend is not included in this repository.

## Features

### For users
- Browse study and sports facilities in one place.
- Search spaces by name or neighborhood.
- Filter spaces by type and availability.
- View facility details, opening hours, address, and capacity.
- See a seat map with free, occupied, and reserved states.
- View periodically refreshed capacity information.
- Access the login and registration flows.
- Access booking and queue entry points from a facility page.
- QR-based check-in and check-out API functions are prepared in the frontend data layer.

### For facility managers
- Manager dashboard with overall occupancy percentage.
- Summary of currently available places and people in queues.
- Occupancy breakdown for each facility.
- Peak-hours chart.

### Interface
- Persian language and right-to-left layout.
- Responsive layouts for different screen sizes.
- Reusable UI components, status badges, loading skeletons, tooltips, and toast notifications.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Framework | Next.js 16 (App Router) |
| UI | React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| Components | shadcn/ui, Radix UI, Base UI |
| Icons | Lucide React |
| Forms & validation | React Hook Form, Zod, `@hookform/resolvers` |
| HTTP client | Axios |
| State management | Zustand |
| Date utilities | jalaali-js |
| Notifications | Sonner |
| QR code support | qrcode.react |

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- Node.js (use a current LTS release)
- npm

### 1. Clone the repository

```bash
git clone https://github.com/Shakiba-Ahrari/spacesync.git
cd spacesync
```

### 2. Install dependencies

```bash
npm install
```

You can also use Yarn if that is your preferred package manager.

### 3. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

The development server supports hot reloading while you edit the source files.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the local development server |
| `npm run build` | Creates an optimized production build |
| `npm run start` | Starts the production server (after building) |
| `npm run lint` | Runs ESLint |

## Application Routes

| Route | Description |
| --- | --- |
| `/` | Landing page and live capacity preview |
| `/spaces` | Browse, search, and filter available spaces |
| `/spaces/[id]` | Facility details, capacity summary, and seat map |
| `/login` | User and manager login |
| `/register` | Create a user account |
| `/admin` | Facility manager dashboard |

## Mock Data and API Integration

The frontend currently uses mock data so the main interface can be explored without a running backend.

The mock mode is controlled by `USE_MOCK` in `api/client.ts` and is currently enabled:

```ts
export const USE_MOCK = true;
```

When a compatible backend is available:

1. Set `USE_MOCK` to `false` in `api/client.ts`.
2. Configure the API base URL using the `NEXT_PUBLIC_API_URL` environment variable.
3. Start the backend and make sure its endpoints match the requests made by the frontend.

If `NEXT_PUBLIC_API_URL` is not set, the API client uses:

```
http://localhost:4000/api
```

The API client attaches the stored authentication token as a Bearer token and handles unauthorized responses by logging out the current user.

### Mock login behavior

In mock mode, authentication is simulated:

- Any phone number can be used to log in.
- A phone number beginning with `0911` is treated as a manager account and redirects to `/admin`.
- Other phone numbers are treated as regular users and redirect to `/spaces`.
- Registration creates a mock regular-user account.

**These are demo behaviors, not production authentication.** Do not use mock credentials or mock tokens for a real deployment.

## Live Capacity Updates

The frontend uses a reusable `usePolling` hook to refresh data periodically. Current refresh intervals include:

- Landing page capacity preview: every 5 seconds.
- Facility seat map and capacity: every 5 seconds.
- Spaces listing: every 8 seconds.
- Manager dashboard: every 10 seconds.

In mock mode, seat status changes are simulated to demonstrate the live-capacity interface. This is not a real-time connection to physical sensors or a deployed booking service.

## Project Structure

The repository is organized around the Next.js App Router, with API modules, reusable components, hooks, stores, schemas, and utilities.

```
spacesync/
├── api/                    # API client and feature API functions
├── app/
│   ├── components/         # Layout, home, space, and dashboard components
│   ├── admin/              # Manager dashboard route
│   ├── login/              # Login route
│   ├── register/           # Registration route
│   ├── spaces/             # Space listing and detail routes
│   ├── globals.css         # Global styles and design tokens
│   ├── layout.tsx          # Root layout, font, header, and footer
│   └── page.tsx            # Landing page
├── components/
│   └── ui/                 # Reusable UI primitives
├── hooks/                  # Shared React hooks (including polling)
├── lib/                    # Utilities and mock data
├── schemas/                # Zod schemas and TypeScript types
├── store/                  # Zustand state stores
├── public/                 # Static assets
├── package.json
└── README.md
```

## Development Notes

- The app uses the Next.js App Router and TypeScript strict mode.
- The root layout sets the document language to Persian (`fa`) and direction to RTL.
- The Vazirmatn font is loaded through `next/font`.
- Shared UI elements are kept in the `components/ui` directory.
- Feature-specific API calls are separated into modules under `api/`.
- Mock data and mock service behavior are intended for frontend development and demonstration.

## Deployment

Build the application before deploying:

```bash
npm run build
npm run start
```

The project can be deployed to a platform that supports Next.js (for example, Vercel). Configure `NEXT_PUBLIC_API_URL` for the deployed backend and disable mock mode before connecting the frontend to a production API.

For production use, ensure that the backend, authentication, booking rules, queue handling, and QR check-in/check-out validation are implemented and secured server-side. Never expose private API secrets in `NEXT_PUBLIC_*` variables.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make your changes and run the available lint/build checks.
4. Open a pull request with a clear description of the changes.

## License

No license file is currently included in this repository. All rights are reserved unless a license is added by the project owner.
