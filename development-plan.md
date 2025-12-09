# Project Blueprint: AI Contract Review Service

## Phase 1: High-Level Architectural Decisions

### 1.1. Architecture Pattern Selection

**Decision:** Modular Monolith

**Rationale:** The project is a single-purpose application with a clear, bounded context. The PRD specifies a "Simple" complexity, local state management, and no external integrations for the MVP. A monolithic architecture will maximize development velocity for a solo developer, simplify deployment, and reduce operational overhead. A modular approach will be used to maintain a clean separation of concerns within the monolith, making it easier to maintain and potentially break out into microservices in the future if required.

### 1.2. Technology Stack Selection

The technology stack is chosen based on modern best practices, developer productivity, and performance. All versions are the latest stable releases as of August 2025.

- **Frontend Framework & UI:**

  - **Framework:** Next.js
  - **Version:** ~15.4.1
  - **Rationale:** Next.js provides a powerful and flexible framework for building modern React applications. Its features like server-side rendering, static site generation, and a rich ecosystem make it an excellent choice for this project. The App Router will be used for its improved data fetching and layout capabilities.
  - **UI Components:** shadcn/ui
  - **Version:** ~0.9.5
  - **Rationale:** shadcn/ui offers a set of accessible and unstyled components that can be easily customized. This approach avoids being locked into a specific design system and allows for rapid UI development that aligns perfectly with the project's visual identity.

- **Backend Runtime & Framework:**

  - **Runtime:** Python
  - **Version:** ~3.13.3
  - **Rationale:** Python's readability, extensive libraries, and strong community support make it a solid foundation for the backend.
  - **Framework:** FastAPI
  - **Version:** ~0.116.1
  - **Rationale:** FastAPI is a high-performance web framework for Python that is easy to learn and use. Its automatic interactive documentation and Pydantic-based data validation will significantly speed up development.

- **Primary Database:**
  - **Database:** MongoDB Atlas (Free Tier)
  - **Rationale:** A NoSQL document database like MongoDB provides the flexibility needed for agile development where data models can evolve. It maps naturally to Python and JavaScript objects, simplifying data access. The free tier of MongoDB Atlas is sufficient for development and early-stage production.

### 1.3. Core Infrastructure & Services (Local Development Focus)

- **Local Development:** The project will be run using simple command-line instructions (`npm run dev` for frontend, `uvicorn main:app --reload` for backend). No containerization is needed for the MVP.
- **File Storage:** A local file system storage will be used for contract uploads. A designated, git-ignored directory (`./uploads`) will be created at the root of the backend project.
- **Authentication:** A library-based approach with JWTs (JSON Web Tokens) will be implemented for securing the API.

### 1.4. Integration and API Strategy

- **API Style:** REST. All APIs will be versioned from the start (e.g., `/api/v1/...`).
- **Standard Formats:** A standard JSON structure for success and error responses will be defined.

## Phase 2: Detailed Module Architecture

### 2.1. Module Identification

- **Domain Modules:**
  - `UserModule`: Manages user authentication and profile data.
  - `ContractAnalysisModule`: Handles contract uploading, analysis configuration, and report generation.
- **Infrastructure Modules:**
  - `DataAccessModule`: Provides a generic interface for interacting with the MongoDB database.
  - `FileStorageModule`: Manages storing and retrieving uploaded contract files.
- **Shared Module:**
  - Contains shared UI components, utility functions, and type definitions used across the application.

### 2.2. Module Responsibilities and Contracts

- **UserModule:**
  - **Responsibilities:** User registration, login, password hashing, JWT generation and validation.
  - **Interface Contract:** `register_user()`, `login_user()`, `get_current_user()`.
- **ContractAnalysisModule:**
  - **Responsibilities:** Manages the lifecycle of a contract analysis, including document upload, configuration, and report generation.
  - **Interface Contract:** `create_analysis()`, `get_analysis_by_id()`, `delete_analysis()`.
- **DataAccessModule:**
  - **Responsibilities:** Provides a generic repository pattern for database operations.
  - **Interface Contract:** `create()`, `get_by_id()`, `update()`, `delete()`.
- **FileStorageModule:**
  - **Responsibilities:** Handles file system operations for storing and retrieving uploaded contracts.
  - **Interface Contract:** `save_file()`, `get_file_path()`, `delete_file()`.

### 2.3. Key Module Design

- **Folder Structure (Backend):**
  ```
  backend/
  ├── app/
  │   ├── api/
  │   │   ├── v1/
  │   │   │   ├── endpoints/
  │   │   │   │   ├── auth.py
  │   │   │   │   └── contract_analysis.py
  │   │   │   └── __init__.py
  │   │   ├── __init__.py
  │   ├── core/
  │   │   ├── config.py
  │   │   └── security.py
  │   ├── db/
  │   │   ├── database.py
  │   │   └── repository.py
  │   ├── models/
  │   │   ├── user.py
  │   │   └── contract_analysis.py
  │   ├── schemas/
  │   │   ├── user.py
  │   │   └── contract_analysis.py
  │   └── services/
  │       ├── user_service.py
  │       └── contract_analysis_service.py
  ├── main.py
  └── requirements.txt
  ```
- **Folder Structure (Frontend):**
  ```
  frontend/
  ├── app/
  │   ├── (auth)/
  │   │   ├── login/
  │   │   │   └── page.tsx
  │   │   └── register/
  │   │       └── page.tsx
  │   ├── dashboard/
  │   │   └── page.tsx
  │   └── layout.tsx
  ├── components/
  │   └── ui/
  ├── lib/
  │   ├── auth.ts
  │   └── api.ts
  └── styles/
  ```

## Phase 3: Tactical Sprint-by-Sprint Plan

### Sprint S0: Project Foundation & Setup

- **Sprint ID & Name:** S0: Project Foundation & Setup
- **Project Context:** This project is to build an AI-powered service that automates the initial contract review and redlining process.
- **Goal:** To establish a fully configured, runnable project skeleton on the local machine, with all necessary credentials and basic styling configured.
- **Tasks:**
  1.  **Developer Onboarding & Repository Setup:**
      - Ask the developer for the URL of their new, empty GitHub repository for this project.
  2.  **Collect Secrets & Configuration:**
      - Ask the user to provide the connection string for their MongoDB Atlas free-tier cluster.
      - Ask the user for the primary and secondary color hex codes for the UI theme.
  3.  **Project Scaffolding:**
      - Create a monorepo structure with `frontend` and `backend` directories.
      - Initialize a Git repository.
      - Create a comprehensive `.gitignore` file at the root.
  4.  **Backend Setup (Python/FastAPI):**
      - Set up a Python virtual environment inside the `backend` directory.
      - Install FastAPI, Uvicorn, Pydantic, python-dotenv, passlib, python-jose.
      - Create a basic file structure: `main.py`, `requirements.txt`.
      - Create `backend/.env.example` and `backend/.env`. Populate `backend/.env` with the `DATABASE_URL`.
  5.  **Frontend Setup (Next.js & shadcn/ui):**
      - Scaffold the frontend application using `create-next-app` in the `frontend` directory.
      - Use the `npx shadcn-ui@latest init` command to initialize shadcn/ui.
      - Configure the `tailwind.config.js` file with the primary and secondary colors provided by the user.
      - Create `frontend/.env.example` and `frontend/.env` for any client-side environment variables.
  6.  **Documentation:**
      - Create a `README.md` file at the project root.
      - Populate it with the project context, technology stack, and setup instructions.
  7.  **"Hello World" Verification:**
      - **Backend:** Create a `/api/v1/health` endpoint that returns `{"status": "ok"}`. Implement the initial database connection logic to MongoDB Atlas.
      - **Frontend:** Create a basic page that fetches data from the backend's `/api/v1/health` endpoint and displays the status.
      - **User Test:** Ask the user to run the frontend and backend and verify that the "Status: ok" message appears on the web page, and the backend console shows a successful database connection.
  8.  **Final Commit:**
      - After the user confirms the "Hello World" test is successful, stage all the created files.
      - Confirm with the user that it's okay to make the first push to the repository.
      - Commit the initial project structure and push to the `main` branch on GitHub.
- **Verification Criteria:** The developer can clone the repository, run `pip install -r requirements.txt` and `uvicorn main:app --reload` in the backend, run `npm install` and `npm run dev` in the frontend, and see a "Status: ok" message on the frontend. The backend application successfully connects to the MongoDB Atlas database on startup. All code is on the `main` branch of the provided GitHub repository.

### Sprint S1: User Authentication & Profiles

- **Sprint ID & Name:** S1: User Authentication & Profiles
- **Project Context:** This sprint builds the foundational user authentication system, which is critical for all personalized features.
- **Previous Sprint's Accomplishments:** Sprint S0 established a local development environment. The Next.js frontend and FastAPI backend are running and can communicate. A connection to MongoDB Atlas is established. The codebase is on the `main` branch in a GitHub repository.
- **Goal:** To implement a complete, secure user registration and login system using JWTs.
- **Relevant Requirements & User Stories:**
  - "As a new visitor, I want to be able to sign up for an account using my email and a secure password."
  - "As a returning user, I want to be able to log in with my credentials to securely access my personal dashboard."
  - "The system must securely store user passwords using one-way hashing."
- **Tasks:**
  1.  **Database Model:**
      - Define a Pydantic model for the `User` collection in the backend.
  2.  **Backend: Registration Logic:**
      - Implement the `POST /api/v1/auth/register` endpoint. It should take an email and password, hash the password, and create a new user in the database.
      - **User Test:** Ask the user to test this endpoint using an API client and verify the new user appears in the MongoDB Atlas collection.
  3.  **Backend: Login Logic:**
      - Implement the `POST /api/v1/auth/login` endpoint. It should verify credentials and return a JWT access token.
      - **User Test:** Ask the user to test this endpoint with both correct and incorrect credentials.
  4.  **Backend: Protected Route:**
      - Create authentication middleware/dependency in FastAPI to validate JWTs.
      - Create a protected endpoint `GET /api/v1/users/me` that returns the current user's data.
      - **User Test:** Ask the user to test this endpoint with and without a valid token.
  5.  **Frontend: UI Pages:**
      - Using shadcn/ui components, build the UI for a login page and a register page.
      - Build a placeholder profile page.
      - **User Test:** Ask the user to review the pages in the browser.
  6.  **Frontend: State & API Integration:**
      - Set up global state management for the user session (React Context).
      - Implement client-side forms for login and registration.
      - Implement logic to store the JWT in local storage and update the global state.
      - Implement logic to protect the profile page from unauthenticated access.
      - The profile page should fetch and display the user's email from the `/api/v1/users/me` endpoint.
      - **User Test:** Ask the user to perform a full end-to-end test: register, log in, view the protected profile page, and log out.
  7.  **Final Commit:**
      - After the user confirms all functionality is working, confirm with the user that the sprint is complete.
      - Commit all changes and push the `main` branch to GitHub.
- **Verification Criteria:** A user can register, log in, view a protected profile page, and log out. Unauthenticated users are redirected from protected pages. User data is correctly stored and secured in MongoDB. All code is on the `main` branch.
