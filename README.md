# ✨ EventPilot AI

### Plan Smarter. Organize Better. Make Every Event Count.

**EventPilot AI** is an AI-powered event planning and management platform that helps organizers turn an event idea into a structured, manageable event plan. It brings AI-assisted planning, budget optimization, venue and agenda management, task tracking, and downloadable event deliverables into one workspace.

Instead of managing event details across scattered documents and spreadsheets, organizers can create an event, generate an AI-assisted master plan, manage its operational details, and export useful files from a single platform.

<p align="center">
  <a href="https://eventpilot-ai-chi.vercel.app/"><strong>🌐 Live Demo</strong></a>
  &nbsp; • &nbsp;
  <a href="https://github.com/Santhosh-KumarB/EventPilot-AI"><strong>💻 Source Code</strong></a>
</p>

---

## 📌 Table of Contents

- [Why EventPilot AI?](#-why-eventpilot-ai)
- [The Problem](#-the-problem)
- [Our Solution](#-our-solution)
- [Key Features](#-key-features)
- [How It Works](#-how-it-works)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [API Overview](#-api-overview)
- [Security](#-security)
- [Deployment](#-deployment)
- [Future Scope](#-future-scope)
- [Contributing](#-contributing)
- [Author](#-author)

---

## 🎯 Why EventPilot AI?

Planning a conference, hackathon, workshop, or corporate event involves many connected responsibilities:

- Defining the event theme and objectives
- Preparing a practical schedule and agenda
- Planning and monitoring the budget
- Shortlisting and managing venues
- Assigning tasks and tracking progress
- Preparing documents for organizers and stakeholders

When these activities are handled separately, it becomes difficult to maintain a clear view of the complete event.

**EventPilot AI brings these planning activities together and uses Google Gemini to assist with event planning and budget decisions.**

## ⚠️ The Problem

Traditional event planning often depends on manual coordination and disconnected tools.

| Common challenge | What it can lead to |
|---|---|
| Manual planning | Time-consuming preparation |
| Scattered information | Difficulty tracking event progress |
| Unclear budget allocation | Overspending or missed costs |
| Separate agenda and task documents | Coordination gaps |
| Repeated document preparation | Extra administrative work |

## 💡 Our Solution

EventPilot AI provides a centralized event workspace with AI-assisted planning and practical event-management tools.

An organizer can create an event, provide relevant details and preferences, generate a master plan with Gemini, and manage the event's budget, venues, agenda sessions, and tasks. The platform also supports generating downloadable deliverables.

---

## 🚀 Key Features

### 1. 🤖 Gemini AI Event Planning

Generate an AI-assisted event master plan using event information, preferences, budget context, and organizer notes.

The planning workflow can help produce:
- Event theme and summary
- Run-of-show and schedule information
- Venue specifications
- Planning and allocation guidelines

Generated plans are saved as revisions, allowing the event workspace to retain the generated plan context.

### 2. 💰 AI Budget Optimization

Use Gemini to generate budget optimization suggestions based on the event and its budget information.

The platform also supports budget item management and summary information, including:
- Estimated amounts
- Confirmed amounts
- Actual expenditure
- Paid amounts
- Remaining budget

### 3. 🏛️ Venue Management

Keep venue candidates organized within each event.

Organizers can create, view, update, and remove venue records, and manage the venue selected for an event.

### 4. 🗓️ Agenda & Session Management

Manage event agenda sessions in one place.

- Create and update sessions
- View sessions in chronological order
- Maintain session timing
- Associate sessions with the event's venue context

### 5. ✅ Event Task Management

Organize event responsibilities with event-specific tasks.

- Create, view, update, and delete tasks
- Filter tasks by status and priority
- Keep operational work connected to its event

### 6. 📄 Multi-Format Deliverable Exports

Generate event deliverables in supported formats:

| Format | Purpose |
|---|---|
| PDF | Shareable event documents |
| ICS | Calendar schedule |
| CSV | Spreadsheet-friendly data |
| JSON | Structured data export / backup |

Generated exports can be listed, downloaded, and deleted through the event workspace.

### 7. 🔐 Secure Personal Event Workspace

EventPilot AI uses Supabase authentication and owner-authorized backend operations. Protected event data and operations are associated with the authenticated user.

---

## 🔄 How It Works

The following flow illustrates the main organizer journey:

```mermaid
flowchart TD
    A([Open EventPilot AI]) --> B[Sign Up or Sign In]
    B --> C[Create an Event]
    C --> D[Add Event Details and Preferences]
    D --> E[Generate AI Master Plan]
    E --> F[Review the Generated Plan]
    F --> G[Manage Event Budget]
    F --> H[Manage Venues and Agenda]
    F --> I[Create and Track Tasks]
    G --> J[Prepare Event Deliverables]
    H --> J
    I --> J
    J --> K[Export PDF / ICS / CSV / JSON]
    K --> L([Event Planning Workspace Ready])
```

### A Simple Example

Imagine an organizer preparing a two-day technology hackathon.

1. The organizer creates a hackathon event.
2. Event details, preferences, notes, and budget context are provided.
3. Gemini assists in generating an event master plan.
4. The organizer manages the budget, venue candidates, agenda sessions, and tasks.
5. When needed, the organizer generates downloadable event deliverables.

*The example describes a typical workflow; the actual generated plan depends on the information supplied and the configured AI service.*

---

## 🏗️ System Architecture

EventPilot AI follows a decoupled monorepo architecture. The Next.js frontend communicates with the Flask backend for AI and protected server-side operations, while Supabase provides authentication and database services.

```mermaid
flowchart TB
    U[Organizer / Browser]

    subgraph FRONTEND["Frontend — Next.js"]
      UI[Next.js App Router]
      AUTH[Supabase Auth Client]
      API[Backend API Client]
    end

    subgraph BACKEND["Backend — Python Flask"]
      FLASK[Flask Application]
      AUTHZ[JWT Authentication and Ownership Checks]
      ROUTES[API Route Blueprints]
      SERVICES[Application Services]
    end

    subgraph SERVICES_EXTERNAL["External Services"]
      GEMINI[Google Gemini AI]
      SUPA[Supabase]
      DB[(PostgreSQL)]
      STORAGE[Supabase Storage]
    end

    U --> UI
    UI --> AUTH
    UI --> API
    API --> FLASK
    FLASK --> AUTHZ
    AUTHZ --> ROUTES
    ROUTES --> SERVICES
    SERVICES --> GEMINI
    SERVICES --> SUPA
    AUTH --> SUPA
    SUPA --> DB
    SUPA --> STORAGE
```

### Architecture Responsibilities

| Layer | Technology | Responsibility |
|---|---|---|
| User interface | Next.js, React, TypeScript | Pages, components, event workspace |
| Styling | Tailwind CSS | Responsive interface and styling |
| Backend API | Python, Flask | Business logic and API endpoints |
| Generative AI | Google Gemini | AI event planning and budget optimization |
| Authentication | Supabase Auth | User sign-up, sign-in, and sessions |
| Database | Supabase PostgreSQL | Persistent application data |
| Access control | Supabase RLS and backend authorization | User and event-level access protection |
| File storage | Supabase Storage | Private generated deliverables |
| Frontend hosting | Vercel | Frontend deployment |
| Backend hosting | Render | Flask API deployment |

### Request Flow

1. The organizer interacts with the Next.js application.
2. The frontend uses Supabase authentication for the user session.
3. Requests that require backend processing are sent to the Flask API.
4. The backend verifies authentication and event ownership for protected operations.
5. Application services interact with Gemini or Supabase as required.
6. The result is returned to the frontend and displayed in the event workspace.

---

## 🧰 Technology Stack

### Frontend
- **Next.js 16** — React framework and App Router
- **React 19** — Component-based user interface
- **TypeScript** — Type-safe frontend development
- **Tailwind CSS 4** — Utility-first styling
- **Lucide React** — Interface icons
- **Supabase SSR / Supabase JS** — Authentication and database client integration

### Backend
- **Python** — Backend development
- **Flask 3** — REST API framework
- **Flask-CORS** — Cross-origin request configuration
- **Gunicorn** — Production WSGI server
- **PyJWT / Cryptography** — Token verification support
- **Flask-Limiter** — API rate limiting

### AI & Data
- **Google Gemini API** — AI-assisted event planning and budget optimization
- **Supabase** — Authentication, PostgreSQL database, and storage

### Deployment
- **Vercel** — Frontend hosting
- **Render** — Backend hosting
- **GitHub** — Source control and project collaboration

---

## 📁 Project Structure

The repository is organized as a frontend + backend monorepo:

```text
EventPilot-AI/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── app/                 # Next.js App Router
│       ├── components/          # Reusable UI components
│       ├── context/             # Application context and auth
│       ├── lib/                 # Client and API utilities
│       └── types/               # TypeScript types
│
├── backend/
│   ├── app/
│   │   ├── routes/              # API route blueprints
│   │   ├── services/            # Business and integration services
│   │   ├── utils/               # Auth, errors, and utilities
│   │   ├── config.py            # Environment configuration
│   │   └── __init__.py          # Flask application factory
│   ├── requirements.txt
│   ├── Procfile
│   ├── render.yaml
│   └── run.py
│
├── supabase/
│   ├── migrations/              # Database migration scripts
│   └── README.md
│
├── docs/
│   ├── architecture.md
│   └── api-spec.md
│
└── README.md
```

---

## ⚙️ Getting Started

Follow these steps to run EventPilot AI locally.

### Prerequisites

Make sure the following are installed:

- [Node.js](https://nodejs.org/) — compatible with the Next.js version in this repository
- [npm](https://www.npmjs.com/)
- [Python](https://www.python.org/) — Python 3.10 or newer recommended
- A [Supabase](https://supabase.com/) project
- A [Google AI Studio](https://aistudio.google.com/) API key

### 1. Clone the Repository

```bash
git clone https://github.com/Santhosh-KumarB/EventPilot-AI.git
cd EventPilot-AI
```

### 2. Configure the Backend

Open a terminal:

```bash
cd backend
python -m venv venv
```

Activate the virtual environment.

**Windows PowerShell**
```powershell
.\venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create the backend environment file:

**Windows PowerShell**
```powershell
Copy-Item .env.example .env
```

**macOS / Linux**
```bash
cp .env.example .env
```

Add the required backend configuration values to `.env`. See [Environment Variables](#-environment-variables).

Start the backend:

```bash
python run.py
```

The local Flask API is configured to run at:

`http://localhost:5000`

Health check:

`http://localhost:5000/api/health`

### 3. Configure the Frontend

Open another terminal from the repository root:

```bash
cd frontend
npm install
```

Create the frontend environment file:

**Windows PowerShell**
```powershell
Copy-Item .env.example .env.local
```

**macOS / Linux**
```bash
cp .env.example .env.local
```

Add the Supabase public configuration and backend API URL to `.env.local`.

Start the development server:

```bash
npm run dev
```

Open:

`http://localhost:3000`

### 4. Production Build

To verify the frontend production build:

```bash
cd frontend
npm run build
```

---

## 🔑 Environment Variables

Do not commit real API keys or secret credentials to GitHub.

### Frontend — `frontend/.env.local`

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase publishable/anon client key |
| `NEXT_PUBLIC_API_URL` | Base URL of the Flask backend |

### Backend — `backend/.env`

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key |
| `GEMINI_MODEL` | Gemini model configured for the backend |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side Supabase service role credential |
| `CORS_ORIGINS` | Allowed frontend origin(s) |
| `FLASK_ENV` | Backend environment configuration |

Use the repository's `.env.example` files as the source of truth for the exact configuration expected by the current code.

> 🔒 **Important:** Never expose `GEMINI_API_KEY` or `SUPABASE_SERVICE_ROLE_KEY` through a `NEXT_PUBLIC_` variable or frontend code.

---

## 🔌 API Overview

The Flask backend organizes its endpoints into route groups.

| API group | Example endpoints | Purpose |
|---|---|---|
| Health | `GET /api/health`, `GET /api/status` | Service health and status |
| Events | `/api/events` | Create, list, retrieve, update, and delete events |
| Event preferences | `/api/events/{event_id}/preferences` | Read and update event preferences |
| AI planning | `POST /api/ai/plan-event` | Generate and save an AI event plan |
| AI budget | `POST /api/ai/budget-optimize` | Generate budget optimization suggestions |
| Budget | `/api/events/{event_id}/budget` | Budget summaries and budget item management |
| Venues | `/api/events/{event_id}/venues` | Venue candidate management |
| Agenda | `/api/events/{event_id}/agenda` | Agenda session management |
| Tasks | `/api/events/{event_id}/tasks` | Event task management |
| Exports | `/api/events/{event_id}/exports` | Generate, list, download, and delete exports |

Protected routes require an authenticated user and enforce event ownership. Refer to the backend route files and `docs/api-spec.md` for implementation details.

---

## 🛡️ Security

Security is an important part of EventPilot AI's architecture.

- **Supabase Authentication:** User sessions are managed through Supabase Auth.
- **Row-Level Security:** Client-accessible database operations are expected to follow Supabase RLS policies.
- **Backend Authentication:** Protected API routes verify authenticated requests.
- **Event Ownership:** Backend operations check that the authenticated user owns the requested event.
- **Server-Side Secrets:** Gemini and Supabase service-role credentials remain on the backend.
- **Rate Limiting:** AI endpoints use rate limiting to reduce excessive requests.
- **CORS Configuration:** Backend origins are configured through environment settings.
- **Private Exports:** Export downloads are served through owner-authorized endpoints.

---

## ☁️ Deployment

EventPilot AI is structured for separate frontend and backend deployments.

### Frontend — Vercel

1. Import the GitHub repository into Vercel.
2. Set the project root directory to `frontend`.
3. Select Next.js as the framework.
4. Configure the frontend environment variables.
5. Deploy the project.

### Backend — Render

1. Create a Web Service connected to the GitHub repository.
2. Set the root directory to `backend`.
3. Configure the Python environment.
4. Build command:

```bash
pip install -r requirements.txt
```

5. Start command:

```bash
gunicorn "app:create_app()" --bind 0.0.0.0:$PORT
```

6. Add the backend environment variables and deploy.
7. Set the frontend's `NEXT_PUBLIC_API_URL` to the deployed backend URL and configure backend CORS to allow the frontend origin.

---

## 🔭 Future Scope

The platform can be extended with additional capabilities, such as:

- Collaborative planning with multiple organizer roles
- Calendar integrations and automated reminders
- Vendor discovery and communication workflows
- Advanced event analytics and post-event reports
- More detailed event templates for conferences, hackathons, workshops, and corporate events
- Enhanced AI-assisted recommendations based on event history

These are potential enhancements and are not presented as currently implemented features.

---

## 🤝 Contributing

Contributions, ideas, and feedback are welcome.

1. Fork the repository.
2. Create a feature branch:

```bash
git checkout -b feature/your-feature-name
```

3. Commit your changes:

```bash
git commit -m "Add: your feature description"
```

4. Push your branch and open a Pull Request.

---

## 👨‍💻 Author

**Santhosh Kumar B**

Final-year B.Tech — Artificial Intelligence and Data Science

- GitHub: [Santhosh-KumarB](https://github.com/Santhosh-KumarB)
- LinkedIn: [Santhosh Kumar B](https://www.linkedin.com/in/santhosh-kumar-b-a092662a6/)
- Live Project: [EventPilot AI](https://eventpilot-ai-chi.vercel.app/)

---

<p align="center">
  <strong>EventPilot AI — From Event Ideas to Organized Execution.</strong>
  <br />
  Built with AI, thoughtful engineering, and a passion for solving real-world problems.
</p>
