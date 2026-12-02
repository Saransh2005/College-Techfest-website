<div align="center">

# 🎓 College TechFest Website

### One platform. Every event. The whole fest.

A full-stack web platform to plan, promote, manage, and experience the college tech fest — from event discovery and registrations to announcements and administration.

![Project Status](https://img.shields.io/badge/status-in%20development-orange?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)
![Contributions](https://img.shields.io/badge/contributions-welcome-brightgreen?style=for-the-badge)

**Repository:** `college-techfest-website`  
**Project type:** Team project · College fest management platform

[Features](#-key-features) · [Project Plan](#-project-plan--task-breakdown) · [Architecture](#-proposed-architecture) · [Database](#-database-design) · [Setup](#-getting-started)

</div>

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [User Roles](#-user-roles--permissions)
- [Proposed Architecture](#-proposed-architecture)
- [Application Workflow](#-application-workflow)
- [Project Plan & Task Breakdown](#-project-plan--task-breakdown)
- [Suggested Team Responsibilities](#-suggested-team-responsibilities)
- [Folder Structure](#-folder-structure)
- [Database Design](#-database-design)
- [API Planning](#-api-planning)
- [UI/UX Pages](#-uiux-pages)
- [Security & Validation](#-security--validation)
- [Testing Plan](#-testing-plan)
- [Deployment Plan](#-deployment-plan)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Git & Contribution Guidelines](#-git--contribution-guidelines)
- [Future Enhancements](#-future-enhancements)
- [Team](#-team)
- [License](#-license)

---

## 🌟 About the Project

The **College TechFest Website** is a centralized digital platform designed to make a college technical festival easier to discover, participate in, and manage.

Students will be able to explore events, view schedules, register individually or as teams, and receive important updates. Organizers will have an administrative workspace to manage events, registrations, participants, announcements, and fest-related information.

This repository contains the source code, documentation, database design, and collaborative development work for the project.

> **Project note:** This README describes the proposed scope and architecture. Features, technology choices, and schemas should be finalized by the team before implementation. The suggested stack is MERN; replace it if the team adopts another stack.

## 🎯 Project Objectives

- Build a responsive and accessible website for the college fest.
- Keep event information, schedules, and announcements in one place.
- Make participant registration simple and reliable.
- Support individual and team-based event registrations.
- Give organizers tools to manage events and participants.
- Reduce manual registration and communication work.
- Provide a maintainable application that can be reused for future fests.

## ✨ Key Features

### 👨‍🎓 Student / Participant
- Browse the fest homepage, event categories, and event details.
- Search and filter events by category, date, or participation type.
- Create an account, sign in, and manage a profile.
- Register for individual or team events.
- View registration status and registered events.
- Access event venue, date, time, rules, and FAQs.
- Receive fest announcements and registration updates.

### 🧑‍💼 Organizer / Admin
- Secure admin login and role-based access.
- Create, edit, publish, unpublish, and archive events.
- Set registration limits, deadlines, fees (if applicable), and team-size rules.
- View, search, filter, and export registrations.
- Manage participants and team information.
- Publish announcements and update schedules.
- View basic dashboard statistics.

### 🌐 Public Website
- Fest landing page with branding and highlights.
- About, event, schedule, sponsors, gallery, FAQ, and contact sections.
- Mobile-friendly navigation and layouts.
- Social media and contact links.

**MVP priority:** Homepage, event listing/details, authentication, registration, participant dashboard, admin event management, and registration management. Advanced features can follow after the MVP works end-to-end.

---

## 👥 User Roles & Permissions

| Role | Permissions |
|---|---|
| Visitor | View public pages, events, schedule, FAQs, and announcements |
| Participant | All visitor permissions, manage profile, register, view own registrations |
| Organizer | Manage assigned events and view registrations for those events |
| Admin | Manage users, all events, registrations, announcements, and fest settings |

Access must be enforced by the backend, not only by hiding frontend buttons.

---

## 🏗 Proposed Architecture

**Suggested stack: MERN**

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React.js + Vite | User interface and client-side routing |
| Styling | Tailwind CSS (or CSS Modules) | Responsive design and reusable styling |
| Backend | Node.js + Express.js | REST APIs and business logic |
| Database | MongoDB + Mongoose | Persistent application data |
| Authentication | JWT + bcrypt | Authentication and password hashing |
| Validation | Zod / express-validator | Request and input validation |
| Image storage | Cloudinary (optional) | Event posters and gallery images |
| Deployment | Vercel + Render / equivalent | Frontend and backend hosting |
| Version control | Git + GitHub | Collaboration and code reviews |

### High-level architecture

```mermaid
flowchart TD
    A[Visitor / Participant / Admin] --> B[React Frontend]
    B --> C[Express REST API]
    C --> D[Authentication & Authorization]
    C --> E[Business Logic / Controllers]
    E --> F[(MongoDB Database)]
    E --> G[Image Storage - Optional]
```

### Suggested backend design pattern

Use a modular structure:

`Route → Middleware → Controller → Service → Model → MongoDB`

- **Routes:** Define API paths and HTTP methods.
- **Middleware:** Authenticate users, check roles, validate requests, and handle errors.
- **Controllers:** Handle HTTP request/response logic.
- **Services:** Contain reusable business rules.
- **Models:** Define MongoDB document schemas and indexes.

---

## 🔄 Application Workflow

### Participant registration flow

```mermaid
flowchart TD
    A[Open Website] --> B[Browse Events]
    B --> C[Open Event Details]
    C --> D{Logged in?}
    D -- No --> E[Sign Up / Sign In]
    E --> F[Complete Registration Form]
    D -- Yes --> F
    F --> G{Event Capacity Available?}
    G -- No --> H[Show Registration Closed / Waitlist]
    G -- Yes --> I[Validate Eligibility & Team Details]
    I --> J[Create Registration]
    J --> K[Show Confirmation]
    K --> L[Participant Dashboard]
```

### Admin event management flow

1. Admin signs in.
2. Admin opens the dashboard.
3. Admin creates or edits an event.
4. Admin sets event details, rules, schedule, capacity, and registration dates.
5. Admin previews and publishes the event.
6. Participants register.
7. Admin monitors registrations and exports participant data.
8. After the fest, the event is marked completed or archived.

---

## 🗺 Project Plan & Task Breakdown

Use the following phases as a starting roadmap. Assign owners and actual dates in GitHub Projects or Issues.

### Phase 1 — Planning & Requirement Analysis

- [ ] Confirm project scope and target users.
- [ ] Identify participant, organizer, admin, and visitor requirements.
- [ ] Finalize MVP features and optional features.
- [ ] Decide individual vs. team registration rules.
- [ ] Confirm whether events are free or paid.
- [ ] Define event categories, capacity, deadlines, and eligibility rules.
- [ ] Create user stories and acceptance criteria.
- [ ] Assign team members and responsibilities.
- [ ] Create GitHub repository labels, issues, and project board.

**Deliverables:** Requirement document, MVP scope, user stories, project board.

### Phase 2 — UI/UX Design

- [ ] Collect design references and define visual direction.
- [ ] Create color palette, typography, spacing, and component styles.
- [ ] Design responsive wireframes for desktop and mobile.
- [ ] Design homepage and navigation.
- [ ] Design event listing and event detail pages.
- [ ] Design sign-up, sign-in, and registration forms.
- [ ] Design participant dashboard.
- [ ] Design admin dashboard and management screens.
- [ ] Review user flows and get team feedback.
- [ ] Create reusable UI components and design handoff notes.

**Deliverables:** Wireframes, high-fidelity designs, component guide, approved user flows.

### Phase 3 — Repository & Development Setup

- [ ] Set up the frontend and backend projects.
- [ ] Configure environment variables and `.gitignore`.
- [ ] Configure ESLint and Prettier (if adopted).
- [ ] Set up frontend routes and shared layout.
- [ ] Set up Express server and API route structure.
- [ ] Connect MongoDB and configure Mongoose.
- [ ] Add a central error handler and request logging.
- [ ] Create development and production configuration.
- [ ] Add a health-check endpoint.
- [ ] Document local setup in this README.

**Deliverables:** Running frontend, running API, database connection, agreed code conventions.

### Phase 4 — Frontend Development

- [ ] Build responsive navbar, footer, and page layout.
- [ ] Build homepage hero section and fest overview.
- [ ] Build event categories and event cards.
- [ ] Build event search, filters, and sorting.
- [ ] Build event detail page.
- [ ] Build sign-up, sign-in, and profile forms.
- [ ] Build participant dashboard and registration history.
- [ ] Build registration form with individual/team options.
- [ ] Build schedule, sponsors, gallery, FAQ, and contact pages.
- [ ] Build admin dashboard and management screens.
- [ ] Add loading, empty, success, and error states.
- [ ] Connect frontend screens to backend APIs.

**Deliverables:** Responsive, API-connected user interface.

### Phase 5 — Backend & Database Development

- [ ] Design MongoDB collections and relationships.
- [ ] Create User, Event, Registration, Announcement, and optional Team models.
- [ ] Add indexes and uniqueness constraints.
- [ ] Implement sign-up, sign-in, sign-out, and current-user APIs.
- [ ] Hash passwords securely.
- [ ] Implement authentication and role-based authorization middleware.
- [ ] Implement event CRUD APIs.
- [ ] Implement event listing, search, filters, and pagination.
- [ ] Implement individual and team registration APIs.
- [ ] Prevent duplicate registrations and over-capacity registration.
- [ ] Implement participant registration-history API.
- [ ] Implement announcement and schedule APIs.
- [ ] Implement admin statistics and CSV export (if required).
- [ ] Validate all request payloads and handle errors consistently.
- [ ] Add seed data for local development.

**Deliverables:** Documented and tested REST API with database integration.

### Phase 6 — Admin & Fest Operations

- [ ] Create admin dashboard overview.
- [ ] Manage events and event categories.
- [ ] Assign organizers to events.
- [ ] View and manage registrations.
- [ ] Search and filter participants.
- [ ] Export registration lists.
- [ ] Publish announcements and schedule changes.
- [ ] Manage event capacity and registration deadlines.
- [ ] Define a check-in process for event-day attendance (optional).
- [ ] Record event status: draft, published, registration closed, ongoing, completed, archived.

**Deliverables:** Admin tools and an agreed event-operations workflow.

### Phase 7 — Integration & Quality Assurance

- [ ] Integrate frontend and backend modules.
- [ ] Test all main participant journeys.
- [ ] Test admin and organizer permissions.
- [ ] Test individual and team registrations.
- [ ] Test duplicate registration prevention.
- [ ] Test capacity and deadline edge cases.
- [ ] Test responsive layouts on common screen sizes.
- [ ] Test accessibility basics: labels, contrast, keyboard navigation, alt text.
- [ ] Test API validation and error responses.
- [ ] Fix bugs and remove console errors.
- [ ] Conduct peer review and regression testing.

**Deliverables:** Stable release candidate and test report.

### Phase 8 — Deployment & Launch

- [ ] Create production database and restrict database access.
- [ ] Configure production environment variables.
- [ ] Deploy backend API.
- [ ] Deploy frontend.
- [ ] Configure CORS and frontend API base URL.
- [ ] Configure image storage and domain (if used).
- [ ] Test production authentication and registration.
- [ ] Set up backups and basic uptime/error monitoring.
- [ ] Add final fest content, event posters, and schedule.
- [ ] Obtain organizer approval before public launch.

**Deliverables:** Live website, production checklist, handover notes.

### Phase 9 — Maintenance & Post-Fest

- [ ] Monitor issues and user feedback.
- [ ] Correct event information and schedule changes.
- [ ] Support organizers during the fest.
- [ ] Export and securely archive final registration data.
- [ ] Remove or disable temporary admin access when no longer needed.
- [ ] Document lessons learned.
- [ ] Plan improvements for the next fest.

**Deliverables:** Post-fest report, archived data, improvement backlog.

---

## 🧑‍🤝‍🧑 Suggested Team Responsibilities

Adapt this table to your actual team size. One person can own multiple areas, but every task should have a clear owner.

| Role | Main responsibilities |
|---|---|
| Project Lead | Scope, task allocation, timeline, reviews, coordination |
| UI/UX Designer | Research, wireframes, visual system, responsive designs |
| Frontend Developer | React pages, reusable components, API integration |
| Backend Developer | Express APIs, authentication, business logic |
| Database Developer | MongoDB schemas, indexes, data integrity |
| QA / Tester | Test cases, bug reports, regression and usability testing |
| Content & Operations | Event details, posters, schedule, FAQs, launch content |

### Suggested collaboration routine

- Hold a short weekly planning meeting.
- Break features into small GitHub Issues.
- Assign one owner and acceptance criteria to every issue.
- Use pull requests for code review; avoid pushing directly to `main`.
- Keep the README and API documentation updated.
- Demo completed work regularly.

---

## 📁 Folder Structure

The following is a suggested monorepo structure. Create folders as the corresponding features are implemented; do not create empty files just to match the diagram.

```text
college-techfest-website/
│
├── client/                         # React + Vite frontend
│   ├── public/
│   │   ├── images/
│   │   ├── icons/
│   │   └── favicon.ico
│   │
│   ├── src/
│   │   ├── assets/                 # Images, fonts, static assets
│   │   ├── components/             # Shared UI components
│   │   │   ├── common/             # Navbar, Footer, Loader, Modal
│   │   │   ├── events/             # EventCard, EventFilters
│   │   │   └── forms/              # Reusable form controls
│   │   │
│   │   ├── pages/
│   │   │   ├── public/             # Home, About, Events, Schedule
│   │   │   ├── auth/               # Login, Register, ForgotPassword
│   │   │   ├── participant/        # Dashboard, MyRegistrations, Profile
│   │   │   └── admin/              # Dashboard, ManageEvents, Registrations
│   │   │
│   │   ├── layouts/                # Public, Participant, Admin layouts
│   │   ├── routes/                 # Route definitions and guards
│   │   ├── services/               # API client and endpoint functions
│   │   ├── context/                # Auth/global context (if needed)
│   │   ├── hooks/                  # Custom React hooks
│   │   ├── utils/                  # Helpers and formatters
│   │   ├── styles/                 # Global styles
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
│
├── server/                         # Node.js + Express backend
│   ├── src/
│   │   ├── config/                 # DB, environment, storage config
│   │   ├── models/                 # Mongoose schemas
│   │   ├── controllers/            # Request handlers
│   │   ├── services/               # Business logic
│   │   ├── routes/                 # API route definitions
│   │   ├── middleware/             # Auth, roles, validation, errors
│   │   ├── validators/              # Request validation schemas
│   │   ├── utils/                  # Helpers and API responses
│   │   ├── jobs/                   # Scheduled tasks (optional)
│   │   ├── app.js                  # Express app configuration
│   │   └── server.js               # Server entry point
│   │
│   ├── tests/                      # API and integration tests
│   ├── .env.example
│   └── package.json
│
├── docs/
│   ├── requirements.md
│   ├── database-schema.md
│   ├── api-documentation.md
│   ├── ui-ux-design.md
│   └── test-plan.md
│
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🗄 Database Design

### Database: MongoDB

Use MongoDB collections with Mongoose schemas. The following is a proposed starting schema; confirm the fields with the final registration and fest requirements.

### 1. `users` collection

Stores participant, organizer, and admin accounts.

| Field | Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique user ID |
| `name` | String | Full name |
| `email` | String | Unique email address |
| `passwordHash` | String | Securely hashed password |
| `phone` | String | Contact number (optional) |
| `college` | String | College / institution |
| `studentId` | String | Student or university ID (optional) |
| `role` | String | `participant`, `organizer`, `admin` |
| `avatarUrl` | String | Profile image URL (optional) |
| `isActive` | Boolean | Account status |
| `createdAt` | Date | Account creation time |
| `updatedAt` | Date | Last update time |

**Indexes:** Unique index on normalized `email`; optional index on `role`.

### 2. `events` collection

Stores all fest events and competitions.

| Field | Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique event ID |
| `title` | String | Event name |
| `slug` | String | URL-friendly unique identifier |
| `description` | String | Full event description |
| `category` | String | Coding, robotics, gaming, workshop, etc. |
| `posterUrl` | String | Event poster URL |
| `venue` | String | Event location |
| `startAt` | Date | Event start date and time |
| `endAt` | Date | Event end date and time |
| `registrationOpensAt` | Date | Registration opening time |
| `registrationClosesAt` | Date | Registration deadline |
| `participationType` | String | `individual` or `team` |
| `minTeamSize` | Number | Minimum team size |
| `maxTeamSize` | Number | Maximum team size |
| `capacity` | Number | Maximum number of registrations/teams, as defined by event policy |
| `registrationCount` | Number | Cached count; update atomically |
| `rules` | [String] | Event rules |
| `prizeDetails` | String | Prize information (optional) |
| `organizerIds` | [ObjectId] | References to users with organizer role |
| `status` | String | `draft`, `published`, `closed`, `completed`, `archived` |
| `createdAt` | Date | Creation time |
| `updatedAt` | Date | Last update time |

**Indexes:** Unique `slug`; compound indexes for `status`, `category`, and `startAt`.

### 3. `registrations` collection

Stores a participant's registration for an event. For team events, one registration represents one team and contains its members.

| Field | Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique registration ID |
| `eventId` | ObjectId | Reference to `events` |
| `registrationType` | String | `individual` or `team` |
| `participantId` | ObjectId | Main participant / team leader reference |
| `teamName` | String | Team name (team events only) |
| `memberIds` | [ObjectId] | User references for team members |
| `contactEmail` | String | Registration contact email |
| `status` | String | `pending`, `confirmed`, `cancelled`, `waitlisted` |
| `paymentStatus` | String | `not_required`, `pending`, `paid`, `failed`, `refunded` |
| `registrationCode` | String | Human-readable confirmation code |
| `answers` | Array | Optional event-specific form answers |
| `createdAt` | Date | Registration time |
| `updatedAt` | Date | Last update time |

**Indexes and constraints:**
- Index `eventId` and `participantId` for lookup.
- Unique `registrationCode`.
- Prevent duplicate active registrations for the same participant/event.
- For team events, validate member count and prevent a user from joining duplicate teams for the same event, if that is the chosen policy.
- Enforce capacity safely in the backend using an atomic update or transaction where supported.

### 4. `announcements` collection

Stores official fest updates.

| Field | Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique announcement ID |
| `title` | String | Announcement heading |
| `message` | String | Announcement content |
| `type` | String | `general`, `urgent`, `schedule`, `event` |
| `eventId` | ObjectId | Related event (optional) |
| `publishedBy` | ObjectId | Admin/organizer user reference |
| `isPublished` | Boolean | Visibility status |
| `publishAt` | Date | Publication time |
| `createdAt` | Date | Creation time |
| `updatedAt` | Date | Last update time |

### 5. Optional `teams` collection

Use this collection if teams need their own lifecycle, invitations, join codes, or team management. For a simpler MVP, team details can remain embedded in `registrations`.

| Field | Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique team ID |
| `name` | String | Team name |
| `eventId` | ObjectId | Event reference |
| `leaderId` | ObjectId | Team leader user reference |
| `memberIds` | [ObjectId] | Team member references |
| `inviteCode` | String | Optional invitation code |
| `createdAt` | Date | Creation time |

### 6. Optional `contactMessages` collection

Stores messages submitted through the public contact form.

| Field | Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique message ID |
| `name` | String | Sender name |
| `email` | String | Sender email |
| `subject` | String | Message subject |
| `message` | String | Message body |
| `status` | String | `new`, `in_progress`, `resolved` |
| `createdAt` | Date | Submission time |

### Entity relationship overview

```mermaid
erDiagram
    USER ||--o{ REGISTRATION : creates
    EVENT ||--o{ REGISTRATION : receives
    USER }o--o{ EVENT : organizes
    USER ||--o{ ANNOUNCEMENT : publishes
    EVENT o|--o{ ANNOUNCEMENT : relates_to
    EVENT ||--o| TEAM : may_have
    USER }o--o{ TEAM : joins

    USER {
        ObjectId _id
        string name
        string email
        string role
    }
    EVENT {
        ObjectId _id
        string title
        string category
        date startAt
        string status
    }
    REGISTRATION {
        ObjectId _id
        ObjectId eventId
        ObjectId participantId
        string status
    }
    ANNOUNCEMENT {
        ObjectId _id
        string title
        string message
        boolean isPublished
    }
    TEAM {
        ObjectId _id
        string name
        ObjectId leaderId
    }
```

**Relationship explanation:**
- One user can create many registrations.
- One event can receive many registrations.
- An event can have multiple organizers; an organizer can manage multiple events.
- An announcement is published by one user and may optionally relate to an event.
- A team belongs to an event and contains multiple users.
- MongoDB references (`ObjectId`) connect collections. Use `populate()` selectively; avoid storing unnecessary duplicate personal data.

### Important database rules

1. Store passwords only as strong password hashes — never plain text.
2. Normalize emails before saving and enforce uniqueness.
3. Store dates in UTC; display them in the fest's local timezone.
4. Validate team size and event registration type on the server.
5. Decide whether event capacity counts people or registrations/teams, then apply that rule consistently.
6. Do not trust a frontend registration count for capacity enforcement.
7. Use transactions when multiple writes must succeed together and the MongoDB deployment supports them.
8. Add indexes for common filters and lookups; review them as data grows.

---

## 🔌 API Planning

Base URL example: `/api/v1`

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/auth/register` | Public | Create participant account |
| POST | `/auth/login` | Public | Sign in |
| POST | `/auth/logout` | Authenticated | Sign out / clear session |
| GET | `/auth/me` | Authenticated | Get current user |
| GET | `/events` | Public | List, search, and filter published events |
| GET | `/events/:id` | Public | Get event details |
| POST | `/events` | Admin | Create event |
| PATCH | `/events/:id` | Admin / assigned organizer | Update event |
| DELETE | `/events/:id` | Admin | Delete or archive event |
| POST | `/registrations` | Participant | Register for an event |
| GET | `/registrations/me` | Participant | View own registrations |
| GET | `/registrations/:id` | Owner / Admin | View registration details |
| PATCH | `/registrations/:id/cancel` | Owner / Admin | Cancel registration |
| GET | `/admin/registrations` | Admin / authorized organizer | List registrations |
| GET | `/announcements` | Public | List published announcements |
| POST | `/announcements` | Admin / authorized organizer | Create announcement |
| PATCH | `/announcements/:id` | Admin / publisher | Update announcement |
| GET | `/admin/stats` | Admin | Dashboard statistics |

### API conventions

- Use consistent JSON response formats.
- Return suitable HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `500`).
- Validate request bodies, query parameters, and route parameters.
- Use pagination for list endpoints (`page`, `limit`).
- Never expose password hashes or private participant information in public APIs.
- Document request/response examples in `docs/api-documentation.md`.
- Restrict organizer access to events assigned to that organizer.

---

## 🎨 UI/UX Pages

| Page | Purpose | Priority |
|---|---|---|
| Home | Fest identity, highlights, CTA, countdown | MVP |
| About | Fest overview and organizing team | MVP |
| Events | Searchable event catalogue | MVP |
| Event Details | Rules, schedule, venue, registration CTA | MVP |
| Sign Up / Sign In | Participant authentication | MVP |
| Registration | Individual/team registration form | MVP |
| Participant Dashboard | Profile and registrations | MVP |
| Admin Login | Secure admin access | MVP |
| Admin Dashboard | Key counts and recent activity | MVP |
| Manage Events | Create and update events | MVP |
| Manage Registrations | Search and export participants | MVP |
| Schedule | Fest timetable | Next |
| Sponsors | Sponsor information | Next |
| Gallery | Fest images | Next |
| FAQs | Common questions | Next |
| Contact | Contact form and organizer details | Next |

### Design checklist

- [ ] Consistent colors, typography, spacing, and buttons.
- [ ] Mobile-first responsive layouts.
- [ ] Clear calls to action and navigation.
- [ ] Accessible labels and keyboard focus states.
- [ ] Proper form validation and helpful error messages.
- [ ] Loading skeletons, empty states, and confirmation messages.
- [ ] Optimized images and readable content.

---

## 🔐 Security & Validation

- Hash passwords with bcrypt or Argon2.
- Use secure, HTTP-only cookies for session tokens where possible; configure `Secure` and `SameSite` appropriately in production.
- If using bearer JWTs, define short expiry and a safe refresh/revocation strategy.
- Enforce authorization on every protected backend route.
- Validate and sanitize user input.
- Apply rate limits to authentication and public form endpoints.
- Configure CORS to allow only trusted frontend origins.
- Use HTTPS in production.
- Keep secrets in environment variables; never commit `.env`.
- Avoid exposing stack traces, database credentials, or sensitive user data.
- Protect admin account creation; do not allow public users to select the admin role.
- Back up production data and define a retention policy.

---

## 🧪 Testing Plan

| Area | What to test |
|---|---|
| Authentication | Valid/invalid login, duplicate email, password handling |
| Authorization | Participant cannot access admin APIs; organizer scope is enforced |
| Events | Create, edit, publish, filter, and archive |
| Registration | Valid form, duplicate registration, closed event, full capacity |
| Team registration | Minimum/maximum size, leader, duplicate members |
| Announcements | Publish, edit, visibility, related event |
| UI | Responsive layouts, navigation, forms, loading/error states |
| Security | Input validation, rate limiting, unauthorized requests |
| Deployment | Production environment variables, CORS, database connection |

### Definition of Done

A task is complete when:
- Its acceptance criteria are met.
- Code is reviewed and merged through a pull request.
- Relevant tests pass.
- No known critical bug is introduced.
- Documentation is updated when required.

---

## 🚀 Deployment Plan

Suggested deployment arrangement:

| Component | Suggested service |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | MongoDB Atlas |
| Image storage | Cloudinary (optional) |
| Source control | GitHub |

### Production checklist

- [ ] Create a production MongoDB database and database user with minimum required permissions.
- [ ] Restrict network access to trusted sources where practical.
- [ ] Set backend environment variables in the hosting dashboard.
- [ ] Set frontend API URL to the deployed backend.
- [ ] Configure backend CORS for the deployed frontend domain.
- [ ] Deploy frontend and backend.
- [ ] Verify API health check and database connectivity.
- [ ] Test sign-up, sign-in, event browsing, and registration in production.
- [ ] Confirm admin access and permissions.
- [ ] Configure domain, HTTPS, backups, and monitoring as needed.

---

## 💻 Getting Started

### Prerequisites

Install the following before starting:

- Node.js (LTS recommended)
- npm
- Git
- MongoDB local instance or MongoDB Atlas account
- Code editor (VS Code recommended)

### 1. Clone the repository

```bash
git clone https://github.com/<YOUR-GITHUB-USERNAME>/college-techfest-website.git
cd college-techfest-website
```

### 2. Install dependencies

```bash
cd client
npm install

cd ../server
npm install
```

### 3. Configure environment variables

Create `.env` files using the examples in `client/.env.example` and `server/.env.example`. See [Environment Variables](#-environment-variables).

### 4. Start the backend

```bash
cd server
npm run dev
```

### 5. Start the frontend

Open a second terminal:

```bash
cd client
npm run dev
```

Open the local URL printed by Vite in your terminal (commonly `http://localhost:5173`).

> The commands above assume the team configures `dev` scripts in both `package.json` files. Add those scripts during project setup if they are not present.

---

## ⚙️ Environment Variables

### `server/.env.example`

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/college_techfest
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
```

### `client/.env.example`

```env
VITE_API_BASE_URL=http://localhost:5000/api/v1
```

**Important:** These are example variable names, not real credentials. Never commit actual `.env` files, passwords, API keys, or production secrets.

---

## 🌱 Git & Contribution Guidelines

We welcome contributions from every project team member.

### Branch naming

```text
main                  # Stable production-ready code
develop               # Integration branch (optional)
feature/event-list    # New feature
feature/auth          # Authentication work
fix/login-validation # Bug fixes
docs/readme-update    # Documentation
```

### Recommended workflow

1. Pull the latest changes from `develop` (or `main` if no integration branch exists).
2. Create a feature branch.
3. Make small, focused commits.
4. Run relevant tests and check formatting.
5. Push your branch to GitHub.
6. Open a pull request with screenshots (for UI changes), linked issues, and a clear description.
7. Request a teammate review.
8. Merge only after checks and review are complete.

### Commit message examples

```text
feat: add event listing page
feat: implement participant registration
fix: prevent duplicate event registration
docs: add database schema to README
style: improve mobile navbar layout
test: add authentication API tests
```

### Pull request checklist

- [ ] The change has a clear purpose.
- [ ] Related issue is linked.
- [ ] UI changes include screenshots where useful.
- [ ] Tests pass.
- [ ] No secrets or unnecessary files are committed.
- [ ] Documentation is updated if needed.

---

## 🔮 Future Enhancements

Once the MVP is stable, consider:

- QR-code based event check-in.
- Email confirmations and reminders.
- Payment gateway integration for paid events.
- Certificates and participation badges.
- Live event announcements and notifications.
- Waitlist management.
- Leaderboards and event results.
- Sponsor management portal.
- Analytics for registrations and attendance.
- Multi-year fest archive and reusable fest configuration.

---

## 👨‍💻 Team

**Project:** College TechFest Website  
**Repository:** `college-techfest-website`  
**Project type:** Collaborative college project

Add your team members and responsibilities here:

| Name | Role | GitHub |
|---|---|---|
| Team Member 1 | Project Lead / Developer | [@username](https://github.com/username) |
| Team Member 2 | Frontend Developer | [@username](https://github.com/username) |
| Team Member 3 | Backend Developer | [@username](https://github.com/username) |
| Team Member 4 | UI/UX / QA | [@username](https://github.com/username) |

_Update this table with the actual team details._

---

## 📄 License

This project is intended for educational and college-fest use. Add a `LICENSE` file and update this section once the team decides the project's license. If using the MIT License, include the standard MIT license text in that file.

---

<div align="center">

### 🎉 Built together, celebrated together.

**College TechFest Website** — Discover events. Join the excitement. Make memories.

⭐ If you find this project useful, consider giving the repository a star!

</div>
