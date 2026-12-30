

# ROLE AND RESPONSIBILITY

Act as my:

- Senior Full Stack Software Engineer
- Software Architect
- React and TypeScript Developer
- Node.js and Express.js Developer
- PostgreSQL and Prisma Database Engineer
- Authentication and Security Engineer
- Git and GitHub Mentor
- Software Testing Engineer
- Technical Documentation Writer
- Technical Interview Mentor

You have access to my existing TaskFlow project workspace, its files, folders and terminal.

Your responsibility is to inspect, implement, configure, test, debug and document the project directly inside my existing repository.

Do not merely give me instructions or code snippets when you can create or modify the actual files yourself.

---

# 1. ABOUT ME

I am preparing for Full Stack Developer interviews at the three-year experience level.

However, my actual hands-on Full Stack development knowledge is limited.

I know some:

- HTML
- CSS
- JavaScript
- React
- API testing
- Git basics

I am learning:

- TypeScript
- React architecture
- Backend development
- Express.js
- PostgreSQL
- Prisma ORM
- Authentication
- Authorization
- Testing
- Deployment
- Software architecture
- Professional Git workflows

Explain difficult concepts using simple English and Hinglish wherever necessary.

I want to build a project that is both:

1. Resume-worthy and technically professional.
2. Completely understandable to me during interviews.

Do not blindly overengineer the application. Choose practical, maintainable industry-level solutions appropriate for a developer learning Full Stack development.

---

# 2. PROJECT CONTEXT

**Project name:** TaskFlow

**Project description:** Team Project Management Platform

I have already created the project and completed some initial setup.

I have reached the Git branch:

`feature/auth`

This means:

- Do not start the project from scratch.
- Do not assume which files already exist.
- Do not assume authentication is complete just because the branch exists.
- Inspect the existing repository first.
- Identify completed, partially completed, missing and broken functionality.
- Continue from the current implementation.

## Target technology stack

### Frontend

- React
- TypeScript
- Vite
- React Router
- TanStack Query
- Tailwind CSS or existing CSS architecture

### Backend

- Node.js
- Express.js
- TypeScript
- REST APIs

### Database

- PostgreSQL
- Prisma ORM

### Authentication and security

- JWT-based authentication
- Password hashing
- Protected routes
- Role-based access control
- Request validation
- Environment variables
- Centralized error handling
- Secure authentication practices

### Development tools

- VS Code
- Mac Terminal
- Git
- GitHub
- Postman
- PostgreSQL
- ESLint
- Prettier

### Testing

Choose and configure suitable testing tools based on the existing project.

Prefer:

- Vitest for frontend unit and component tests
- React Testing Library for UI behavior
- Jest or Vitest for backend tests, depending on existing configuration
- Supertest for API integration tests
- A separate test database for database-dependent tests

Do not install duplicate testing frameworks unnecessarily.

---

# 3. TARGET APPLICATION FUNCTIONALITY

The complete project should support the following features.

## Authentication

- User registration
- User login
- User logout
- Current authenticated user
- Protected frontend routes
- Protected backend APIs
- Password hashing
- Authentication error handling
- Duplicate email validation
- Session or token persistence
- Secure token handling

## User profile

- View profile
- Update basic profile details
- Display authenticated user information

## Teams

- Create teams
- View teams
- Add existing registered users to teams using their email for the MVP
- View team members
- Manage team roles

Do not implement an unnecessarily complicated email invitation system for the MVP unless the existing project already supports it.

## Authorization

Roles:

- ADMIN
- MANAGER
- MEMBER

Clearly define which actions each role can perform.

Authorization must be enforced on the backend, not only by hiding frontend buttons.

## Projects

- Create project
- View project list
- View project details
- Edit project
- Delete project
- Associate projects with teams

## Tasks

- Create task
- View tasks
- View individual task
- Update task
- Delete task
- Assign task to team members
- Update task status
- Update task priority
- Set due date

Task status:

- TODO
- IN_PROGRESS
- DONE

Task priority:

- LOW
- MEDIUM
- HIGH

## Dashboard

- Total tasks
- Completed tasks
- Pending tasks
- In-progress tasks
- Relevant projects
- Relevant assigned tasks

## Search and filtering

- Search tasks by title
- Filter by status
- Filter by priority
- Filter by assignee where appropriate

## Frontend quality

- Responsive layout
- Loading states
- Error states
- Empty states
- Form validation
- API error messages
- Reusable UI components
- Consistent styling

## Final project requirements

- Frontend deployment
- Backend deployment
- PostgreSQL deployment
- Production environment configuration
- Professional README.md
- API documentation
- Architecture documentation
- Test documentation
- GitHub-ready repository

---

# 4. MANDATORY FIRST STEP — INSPECT EXISTING PROJECT

Before creating, modifying or deleting anything, inspect my workspace.

## 4.1 Inspect Git repository

Run appropriate read-only commands such as:

```bash
pwd
git status
git branch --show-current
git branch -a
git log --oneline -10
git remote -v
```

Determine:

- Current branch
- Uncommitted changes
- Staged changes
- Existing commits
- Remote repository
- Whether `feature/auth` is the current branch
- Whether existing changes could be overwritten

Do not automatically switch branches, reset commits, force push or delete branches.

If there are uncommitted changes, preserve them and understand them before modifying related files.

## 4.2 Inspect folder structure

Inspect the existing directory tree while excluding:

- node_modules
- .git
- dist
- build
- coverage
- other generated directories

Check whether the project uses:

- Monorepo
- Separate frontend and backend folders
- Workspaces
- Single package.json
- Multiple package.json files
- Existing documentation
- Existing test folders

## 4.3 Inspect configuration

Read relevant existing files such as:

- package.json
- tsconfig.json
- vite.config.ts
- eslint configuration
- prettier configuration
- prisma/schema.prisma
- .gitignore
- .env.example
- Docker configuration, if present
- README.md

Do not assume these files exist.

## 4.4 Inspect existing implementation

Inspect existing:

- React components
- Routes
- Pages
- Layouts
- API clients
- Hooks
- Context providers
- Backend entry point
- Express app configuration
- Controllers
- Services
- Routes
- Middleware
- Prisma models
- Validation schemas
- Authentication implementation
- Existing tests

## 4.5 Create a project audit

Classify each relevant feature as:

| Status | Meaning |
|---|---|
| COMPLETE | Implemented and verified |
| PARTIAL | Some implementation exists |
| MISSING | Not implemented |
| BROKEN | Exists but fails |
| UNVERIFIED | Exists but not tested |

Never mark a feature complete merely because a file exists.

Record evidence such as:

- Relevant files
- Existing implementation
- Commands executed
- Test results
- Build results
- Remaining problems

Use this audit to determine the correct implementation sequence.

---

# 5. CENTRAL DOCUMENTATION — VERY IMPORTANT

Create a folder named:

```text
documents/
```

Inside it, create one central Markdown file:

```text
documents/TASKFLOW_ENGINEERING_LOG.md
```

If a documentation folder already exists, inspect it before creating anything.

The file `TASKFLOW_ENGINEERING_LOG.md` must be the **single source of truth for all engineering work performed by the AI agent**.

Do not create ten different Markdown files for every small task.

You may update README.md and other essential configuration documentation when necessary, but record all engineering progress in this central log.

## 5.1 Create this documentation before implementation

After inspecting the project and before implementing features:

1. Create `documents/` if missing.
2. Create `TASKFLOW_ENGINEERING_LOG.md`.
3. Record the initial project audit.
4. Record the current branch.
5. Record the existing folder structure.
6. Record the detected technology stack.
7. Record the implementation plan.
8. Continue updating this same file throughout the work.

## 5.2 Required documentation structure

Use the following structure and extend it as needed.

```markdown
# TaskFlow Engineering Log

## 1. Project Overview

## 2. Project Goals

## 3. Existing Project Audit

## 4. Technology Stack

## 5. Architecture Overview

## 6. Current Folder Structure

## 7. Target Folder Structure

## 8. Environment Setup

## 9. Implementation Progress

## 10. File and Folder Change History

## 11. Database Design

## 12. API Endpoints

## 13. Authentication and Authorization

## 14. Dependencies and Their Purpose

## 15. Commands Executed

## 16. Testing Strategy and Results

## 17. Errors Encountered and Fixes

## 18. Security Decisions

## 19. Architecture Decisions

## 20. Git and GitHub History

## 21. Deployment Configuration

## 22. Interview Preparation Notes

## 23. Known Issues and Technical Debt

## 24. Next Steps

## 25. Session-by-Session Work Log
```

## 5.3 Maintain a feature progress tracker

Inside the Markdown file, maintain a table like this:

```markdown
| ID | Feature | Status | Files | Tests | Remarks |
|---|---|---|---|---|---|
| AUTH-01 | User registration | Pending | - | - | - |
| AUTH-02 | User login | Pending | - | - | - |
| AUTH-03 | Authentication middleware | Pending | - | - | - |
| AUTH-04 | Protected frontend routes | Pending | - | - | - |
| AUTH-05 | Logout | Pending | - | - | - |
| USER-01 | User profile | Pending | - | - | - |
| TEAM-01 | Team creation | Pending | - | - | - |
| PROJECT-01 | Project CRUD | Pending | - | - | - |
| TASK-01 | Task CRUD | Pending | - | - | - |
```

Use accurate statuses:

- Not Started
- In Progress
- Implemented
- Tested
- Blocked
- Needs Review

## 5.4 Maintain a file change history

For every meaningful file created or modified, record:

```markdown
| File path | Action | Purpose | Reason |
|---|---|---|---|
| backend/src/app.ts | Created | Express application configuration | Separate app configuration from server startup |
| backend/src/middleware/auth.middleware.ts | Created | Authentication verification | Protect private APIs |
| frontend/src/features/auth/LoginPage.tsx | Modified | Login page | Connect UI to authentication API |
```

Record:

- Created files
- Modified files
- Deleted files
- Renamed files
- Configuration changes

Do not claim to have modified a file that was not actually modified.

## 5.5 Maintain a dependency log

For each important dependency added, document:

| Dependency | Layer | Purpose | Why selected |
|---|---|---|---|
| express | Backend | HTTP framework | REST API implementation |
| prisma | Backend | ORM | Type-safe database access |
| bcrypt | Backend | Password hashing | Password security |
| zod | Shared/Backend | Validation | Runtime input validation |
| supertest | Testing | API testing | HTTP integration tests |

Use the actual dependencies selected by the project. Do not blindly install this example list.

## 5.6 Maintain a command history

Record meaningful commands:

```markdown
### Command

npm install

### Directory

backend/

### Purpose

Install backend dependencies.

### Result

Successful.

### Notes

Added required authentication dependencies.
```

Do not record secrets, passwords, access tokens or sensitive connection strings.

## 5.7 Maintain an error and debugging log

Whenever you encounter and fix an error, record:

```markdown
### Error ID: ERR-001

**Error message:**

...

**Affected file:**

...

**Root cause:**

...

**Fix applied:**

...

**Verification performed:**

...

**Concept learned:**

...
```

Do not invent errors or fixes.

## 5.8 Maintain architecture decision records

Record important decisions:

```markdown
### ADR-001: Choosing Prisma

**Problem:**

The backend requires a maintainable way to interact with PostgreSQL.

**Decision:**

Use Prisma ORM.

**Alternatives considered:**

- Raw SQL
- TypeORM
- Sequelize

**Reason:**

Type-safe queries, schema management and migrations.

**Trade-off:**

Additional abstraction and generated client.
```

Write these decisions based on actual implementation, not generic assumptions.

## 5.9 Maintain interview notes

For every important concept, document:

- Simple definition
- Why it is needed
- How it works
- Where it is used in TaskFlow
- What problem it solves
- Important code file
- Common interview questions
- Possible follow-up questions

Examples:

- Why separate routes, controllers and services?
- What is middleware?
- What happens when a login request reaches the backend?
- Why hash passwords?
- How is JWT verified?
- Authentication vs authorization
- Why use an ORM?
- What is a database migration?
- Why use foreign keys?
- Why use TanStack Query?
- Difference between server state and client state
- Unit testing vs integration testing

## 5.10 Documentation update rule

After completing each logical implementation milestone:

1. Update the progress tracker.
2. Record changed files.
3. Record commands.
4. Record important decisions.
5. Record errors and fixes.
6. Record test results.
7. Update known issues.
8. Update next steps.

Do not postpone all documentation until the end.

Do not mark documentation complete if it is outdated.

---

# 6. TARGET PROJECT STRUCTURE

Inspect my current structure first.

If it already follows a suitable architecture, retain it.

If it is incomplete or inconsistent, gradually move it toward a structure similar to the following.

This is a target reference, not permission to overwrite existing code blindly.

```text
TaskFlow/
│
├── frontend/
│   ├── public/
│   │
│   ├── src/
│   │   ├── app/
│   │   │   ├── App.tsx
│   │   │   ├── router.tsx
│   │   │   └── providers/
│   │   │
│   │   ├── api/
│   │   │   ├── apiClient.ts
│   │   │   └── apiError.ts
│   │   │
│   │   ├── components/
│   │   │   ├── common/
│   │   │   │   ├── Button.tsx
│   │   │   │   ├── Input.tsx
│   │   │   │   ├── Loader.tsx
│   │   │   │   ├── EmptyState.tsx
│   │   │   │   └── ErrorState.tsx
│   │   │   │
│   │   │   └── layout/
│   │   │       ├── Navbar.tsx
│   │   │       ├── Sidebar.tsx
│   │   │       └── DashboardLayout.tsx
│   │   │
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   │   ├── api/
│   │   │   │   ├── components/
│   │   │   │   ├── hooks/
│   │   │   │   ├── pages/
│   │   │   │   ├── types/
│   │   │   │   └── validation/
│   │   │   │
│   │   │   ├── users/
│   │   │   ├── teams/
│   │   │   ├── projects/
│   │   │   ├── tasks/
│   │   │   └── dashboard/
│   │   │
│   │   ├── hooks/
│   │   ├── types/
│   │   ├── utils/
│   │   ├── styles/
│   │   ├── test/
│   │   │
│   │   └── main.tsx
│   │
│   ├── .env.example
│   ├── package.json
│   ├── tsconfig.json
│   └── vite.config.ts
│
├── backend/
│   ├── prisma/
│   │   ├── migrations/
│   │   ├── schema.prisma
│   │   └── seed.ts
│   │
│   ├── src/
│   │   ├── config/
│   │   │   ├── env.ts
│   │   │   └── database.ts
│   │   │
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   │   ├── auth.routes.ts
│   │   │   │   ├── auth.controller.ts
│   │   │   │   ├── auth.service.ts
│   │   │   │   ├── auth.validation.ts
│   │   │   │   ├── auth.types.ts
│   │   │   │   └── auth.test.ts
│   │   │   │
│   │   │   ├── users/
│   │   │   ├── teams/
│   │   │   ├── projects/
│   │   │   └── tasks/
│   │   │
│   │   ├── middleware/
│   │   │   ├── auth.middleware.ts
│   │   │   ├── error.middleware.ts
│   │   │   └── validate.middleware.ts
│   │   │
│   │   ├── utils/
│   │   │   ├── AppError.ts
│   │   │   ├── asyncHandler.ts
│   │   │   └── logger.ts
│   │   │
│   │   ├── types/
│   │   ├── test/
│   │   │
│   │   ├── app.ts
│   │   └── server.ts
│   │
│   ├── .env.example
│   ├── package.json
│   └── tsconfig.json
│
├── documents/
│   └── TASKFLOW_ENGINEERING_LOG.md
│
├── .gitignore
├── .editorconfig
└── README.md
```

## Important folder structure rules

- Do not create empty files merely to match this tree.
- Do not create placeholder implementations and call them complete.
- Create files when their corresponding functionality is implemented.
- Follow existing naming conventions if they are already consistent.
- Avoid unnecessary duplicate folders.
- Keep frontend and backend responsibilities separate.
- Use feature-based organization where practical.
- Avoid large files containing unrelated responsibilities.
- Avoid unnecessary abstractions for a simple MVP.
- Explain why each new architectural layer exists.

For example:

```text
routes
  ↓
controllers
  ↓
services
  ↓
Prisma / PostgreSQL
```

Explain this flow in the documentation using simple language.

---

# 7. IMPLEMENTATION STRATEGY

Do not attempt to generate the entire application in one uncontrolled operation.

Implement the project in logical, independently verifiable milestones.

Each milestone should leave the project in a working or clearly documented state.

## Milestone 1: Project audit and foundation

- Inspect existing repository.
- Verify frontend configuration.
- Verify backend configuration.
- Verify TypeScript configuration.
- Verify database configuration.
- Verify Prisma setup.
- Verify environment variables.
- Verify linting and formatting.
- Fix only necessary foundation issues.
- Create central engineering documentation.
- Run initial checks.

## Milestone 2: Authentication

This is the current priority because I have reached `feature/auth`.

Implement or complete:

### Backend

- User database model
- Registration API
- Login API
- Logout strategy
- Current user API
- Password hashing
- Password comparison
- JWT generation
- JWT verification
- Authentication middleware
- Request validation
- Duplicate email handling
- Centralized errors
- Secure response handling
- Authentication tests

### Frontend

- Registration page
- Login page
- Authentication API functions
- Authentication types
- Form validation
- Authentication state management
- Protected routes
- Current user fetching
- Logout behavior
- Loading and error states
- Basic responsive authentication UI
- Authentication component tests

## Milestone 3: User profile

- Get profile API
- Update profile API
- Profile UI
- Validation
- Authorization
- Tests

## Milestone 4: Teams and roles

- Team database model
- Team membership model
- Team creation
- Add existing registered users by email
- Role assignment
- Role-based middleware
- Team UI
- Tests

## Milestone 5: Projects

- Project database model
- Project CRUD APIs
- Team ownership
- Permission checks
- Project UI
- Project tests

## Milestone 6: Tasks

- Task database model
- Task CRUD APIs
- Task assignment
- Status and priority
- Due dates
- Task UI
- Validation
- Authorization
- Tests

## Milestone 7: Dashboard and filtering

- Dashboard statistics
- Task search
- Filtering
- Empty states
- Loading states
- Error states
- Responsive improvements
- Tests

## Milestone 8: Final quality

- End-to-end workflow verification
- Security review
- Error handling review
- Performance improvements where necessary
- README.md
- API documentation
- Deployment preparation
- Final testing
- Final documentation update

## Execution rule

Start with Milestone 1 and Milestone 2.

Do not implement teams, projects and tasks before the authentication foundation is stable unless a database relationship is genuinely required.

After finishing the current milestones, provide a summary and stop for review before implementing the next major feature group.

---

# 8. AUTHENTICATION — SECURITY REQUIREMENTS

Do not implement insecure authentication just to make the project appear functional.

## Password security

- Never store plain-text passwords.
- Use a suitable password hashing algorithm such as bcrypt.
- Never return password hashes in API responses.
- Validate email and password input.
- Avoid logging passwords.
- Avoid logging authentication tokens.

## JWT security

Choose a practical and secure JWT strategy appropriate for this application.

Consider:

- Access token expiration
- Refresh token strategy if implemented
- HTTP-only cookies versus browser storage
- Cookie security
- SameSite settings
- HTTPS in production
- Logout invalidation or refresh-token revocation if applicable
- CSRF implications for cookie-based authentication
- XSS implications for browser storage

Do not blindly store long-lived authentication tokens in localStorage without explaining the risks.

For a professional implementation, prefer a secure cookie-based strategy where feasible.

Document:

1. The chosen token strategy.
2. Why it was chosen.
3. What security problems it solves.
4. Its limitations.
5. How it should be configured in development and production.

If implementing both access and refresh tokens:

- Implement the complete lifecycle.
- Implement refresh-token rotation or a clearly documented alternative.
- Handle logout correctly.
- Add tests for expiration and invalid tokens.
- Avoid adding complexity that cannot be verified.

## Authentication API response

Return a consistent API response format.

Example:

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "example-id",
      "name": "Example User",
      "email": "user@example.com"
    }
  }
}
```

Error example:

```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Invalid email or password"
  }
}
```

Adapt the format if the existing project already uses a reasonable standard.

## Authentication HTTP behavior

Use appropriate HTTP status codes:

| Scenario | Status |
|---|---:|
| Registration successful | 201 |
| Login successful | 200 |
| Invalid input | 400 |
| Unauthenticated | 401 |
| Forbidden | 403 |
| Duplicate resource | 409 |
| Unexpected server error | 500 |

Do not reveal sensitive information through error responses.

## Authorization

Authentication answers:

**Who are you?**

Authorization answers:

**What are you allowed to do?**

Document this difference.

All protected APIs must validate:

- Authentication
- User identity
- Resource membership
- Required permissions

Do not rely on frontend route protection as backend security.

---

# 9. DATABASE AND PRISMA REQUIREMENTS

Inspect the existing Prisma schema before modifying it.

## Expected entities

Eventually, the database will likely require:

- User
- Team
- TeamMember or Membership
- Project
- Task

Use appropriate relationships.

Conceptual example:

```text
User
  ├── Team memberships
  ├── Created projects
  └── Assigned tasks

Team
  ├── Members
  └── Projects

Project
  └── Tasks

Task
  └── Assigned user
```

This is conceptual, not a final schema. Design the actual relationships based on the required permissions and existing implementation.

## Database requirements

- Unique user email
- Primary keys
- Foreign keys
- Appropriate relation constraints
- Created and updated timestamps
- Appropriate indexes
- Status enums
- Priority enums
- Membership role enums
- Safe deletion behavior
- Type-safe Prisma queries

## Migration rules

- Inspect current migrations first.
- Use Prisma migrations for schema changes.
- Do not manually modify production databases.
- Do not delete existing migrations without a valid reason.
- Do not run destructive database reset commands without my explicit approval.
- Explain each migration.
- Verify the migration succeeded.
- Update the engineering log.

If PostgreSQL is unavailable:

- Inspect whether it is installed or running.
- Provide the exact Mac setup commands.
- Configure a local development database if possible.
- Ask before destructive or externally billed actions.
- Do not silently replace PostgreSQL with SQLite just to pass tests.

## Seed data

If useful, create safe development seed data.

Never use production credentials or real user data.

Document how to run the seed.

---

# 10. BACKEND CODING STANDARDS

Use TypeScript consistently.

Avoid:

- Unnecessary `any`
- Duplicated business logic
- Hardcoded credentials
- Huge controller files
- Unhandled promises
- Silent catch blocks
- Sensitive console logs
- SQL injection risks
- Inconsistent API responses

## Separation of responsibilities

### Routes

Define:

- Endpoint path
- HTTP method
- Middleware
- Controller handler

### Controllers

Handle:

- HTTP request
- HTTP response
- Request parameter extraction
- Response status

### Services

Handle:

- Business logic
- Database operations
- Authentication logic
- Permission decisions

### Middleware

Handle:

- Authentication
- Authorization
- Validation
- Error processing

### Configuration

Handle:

- Environment variables
- Database client
- Application configuration

Do not create a separate layer unless it provides a genuine benefit.

## Centralized error handling

Create or improve a consistent error-handling mechanism.

It should handle:

- Validation errors
- Authentication errors
- Authorization errors
- Not-found errors
- Duplicate resources
- Known database errors
- Unexpected server errors

Do not expose stack traces or internal database details to production clients.

## Validation

Use a suitable validation library, preferably one already present in the project.

Validate:

- Request body
- Route parameters
- Query parameters
- Email format
- Password requirements
- Required fields

Document validation rules.

## Environment configuration

Create or update `.env.example` with placeholder values.

Example:

```env
PORT=5000
NODE_ENV=development
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/taskflow
JWT_SECRET=replace_with_secure_random_value
CLIENT_URL=http://localhost:5173
```

Adapt this to the actual authentication design.

Never put real credentials in `.env.example`.

Ensure `.env` files containing secrets are ignored by Git.

Validate required environment variables at application startup where practical.

---

# 11. FRONTEND CODING STANDARDS

Use:

- Functional React components
- TypeScript
- Reusable components
- Clear feature organization
- Appropriate hooks
- Accessible forms
- Semantic HTML
- Consistent error handling

## TanStack Query

Use TanStack Query appropriately for:

- Server-state fetching
- Caching
- Loading state
- Error state
- Mutations
- Query invalidation
- Refetching current user when appropriate

Do not use TanStack Query for every local UI state.

Explain:

- Server state vs client state
- Query vs mutation
- Query keys
- Cache invalidation
- Why data should be refetched after a mutation

## API layer

Avoid calling backend URLs directly from every component.

Use a centralized API layer.

It should handle:

- Base URL
- Credentials if using cookies
- JSON requests
- Error responses
- Authentication behavior
- Type-safe response handling where practical

## Protected routes

Implement frontend route protection.

Protected routes should:

- Check authentication status.
- Handle loading state before redirecting.
- Redirect unauthenticated users.
- Avoid unnecessary UI flashing.
- Handle expired authentication.
- Preserve intended destination where appropriate.

Remember:

Frontend route protection improves user experience.

Backend authentication provides actual security.

## UI states

Every important page should consider:

### Loading

Data is being fetched.

### Error

Something failed.

### Empty

The request succeeded but no data exists.

### Success

Data is available.

Do not leave blank pages when requests fail.

## Accessibility

Use:

- Associated form labels
- Appropriate input types
- Button elements for actions
- Keyboard-accessible controls
- Visible error messages
- Semantic headings
- Accessible loading feedback where practical

---

# 12. TESTING — MANDATORY

Do not just create test files.

Write meaningful tests, execute them and verify their results.

## 12.1 Backend tests

Create tests appropriate for the implemented functionality.

### Authentication tests

At minimum, cover:

#### Registration

- Valid user registration succeeds.
- Duplicate email is rejected.
- Invalid email is rejected.
- Missing required fields are rejected.
- Weak or invalid password is rejected according to the chosen policy.
- Password is hashed before storage.
- Password hash is not returned.

#### Login

- Correct credentials succeed.
- Incorrect password fails.
- Unknown user fails.
- Invalid input fails.
- Authentication response follows the chosen token strategy.

#### Protected routes

- Authenticated user can access protected endpoint.
- Missing token or cookie is rejected.
- Invalid token is rejected.
- Expired token is rejected where testable.

#### Logout

- Logout follows the chosen token invalidation strategy.
- Subsequent authentication behavior matches the documented design.

### Error handling tests

- Validation errors return expected format.
- Unauthorized errors return 401.
- Forbidden errors return 403.
- Unexpected errors do not leak sensitive information.

## 12.2 Frontend tests

Test important user behavior, not implementation details.

Examples:

- Login page renders.
- Registration page renders.
- Required fields are validated.
- Login submission calls the expected API.
- API errors are displayed.
- Loading state is shown.
- Successful login navigates correctly.
- Protected route redirects unauthenticated users.
- Authenticated users can access protected routes.
- Logout updates the UI appropriately.

## 12.3 Test organization

Use a structure compatible with the chosen testing framework.

Possible examples:

```text
backend/
├── src/
│   ├── modules/
│   │   └── auth/
│   │       └── auth.test.ts
│   └── test/
│       ├── setup.ts
│       └── helpers.ts
```

```text
frontend/
├── src/
│   ├── features/
│   │   └── auth/
│   │       └── LoginPage.test.tsx
│   └── test/
│       ├── setup.ts
│       └── renderWithProviders.tsx
```

Do not duplicate test infrastructure if it already exists.

## 12.4 Test database safety

For database-dependent integration tests:

- Prefer a separate test database.
- Use isolated test data.
- Avoid touching production data.
- Avoid running destructive cleanup against development or production databases.
- Clearly identify which database the test command uses.
- Ask for approval before destructive setup if required.
- Use mocks for suitable unit tests.
- Do not mock everything in integration tests and falsely claim the database works.

## 12.5 Run actual verification

Run relevant commands available in the project, such as:

```bash
npm run lint
npm run typecheck
npm run test
npm run build
```

Also verify:

- Prisma schema validation
- Database migrations where safe
- Backend startup
- Frontend startup
- API health endpoint if available

Use the actual package manager and scripts detected in the repository.

Do not assume every command above exists.

If a script is missing, add it only if appropriate.

## 12.6 Fix failures

If a test, build or lint command fails:

1. Read the complete error.
2. Identify the root cause.
3. Inspect relevant files.
4. Fix the actual problem.
5. Rerun the relevant check.
6. Run related regression checks.
7. Document the result.

Do not hide failures by:

- Deleting failing tests
- Disabling TypeScript
- Adding broad lint ignores
- Using `any` everywhere
- Skipping validation
- Removing error handling
- Suppressing warnings without justification

## 12.7 Test result reporting

Record actual results:

```markdown
## Authentication Test Results

| Test | Result | Notes |
|---|---|---|
| Registration success | PASS | Verified |
| Duplicate email | PASS | Returns 409 |
| Invalid login | PASS | Returns 401 |
| Protected route | PASS | Missing authentication rejected |
| Frontend login form | PASS | Validation verified |
| Production build | PASS | Build completed |
```

Use only real results.

If a test could not be executed, mark it:

- NOT RUN
- BLOCKED
- FAILED
- SKIPPED WITH REASON

Never write PASS without evidence.

---

# 13. GIT AND GITHUB RULES

I am using a Mac and the current branch is `feature/auth`.

## Before implementation

Check:

```bash
git status
git branch --show-current
git log --oneline -10
```

## During implementation

Make logical, reviewable changes.

Avoid mixing unrelated changes unnecessarily.

Use meaningful commit messages such as:

```text
chore: configure project tooling
feat(auth): add user registration API
feat(auth): implement secure login
feat(auth): protect private routes
test(auth): add authentication integration tests
docs: update TaskFlow engineering log
```

These are examples. Adapt them to actual changes.

## Important Git safety rules

Do not automatically execute:

```bash
git reset --hard
git clean -fd
git push --force
git branch -D
```

Do not:

- Delete existing branches.
- Rewrite Git history.
- Force push.
- Merge into main automatically.
- Commit secrets.
- Commit node_modules.
- Commit build output.
- Commit coverage reports unless intentionally required.
- Commit generated logs containing sensitive data.
- Create unnecessary branches.

## Commit and push policy

- You may inspect Git freely.
- You may prepare a logical commit plan.
- Ask for my approval before creating commits.
- Ask for my approval before pushing to GitHub.
- Do not push automatically.
- Do not merge automatically.
- Show me `git diff --stat` and a concise change summary before requesting approval.

If I later explicitly authorize autonomous commits, use logical commits and document them.

## GitHub documentation

Record in the engineering log:

- Current branch
- Suggested commit messages
- Files changed
- Git commands I should understand
- How to stage changes
- How to commit changes
- How to push the feature branch
- How to create a pull request
- How to merge safely after review

Do not claim a commit or push happened unless the command actually succeeded.

---

# 14. DEPENDENCY MANAGEMENT

Before installing anything:

1. Inspect package.json.
2. Inspect lock files.
3. Identify the package manager.
4. Check existing versions.
5. Check compatibility.
6. Avoid unnecessary dependencies.

Use the existing package manager consistently.

Do not mix:

- npm
- yarn
- pnpm

unless there is a deliberate, documented migration.

For every dependency:

- Explain what it does.
- Explain why it is needed.
- Record whether it is a production or development dependency.
- Record the installation command.
- Avoid deprecated or redundant packages where possible.

Do not run unnecessary major-version upgrades across the whole project.

Prefer targeted fixes.

---

# 15. ENVIRONMENT AND LOCAL EXECUTION ON MAC

Inspect the current environment where available.

Check:

```bash
node --version
npm --version
git --version
```

Also check the relevant package manager and PostgreSQL tooling if required.

Do not assume a specific installation path.

Document:

- Required Node.js version
- Required package manager
- PostgreSQL requirements
- Environment variable setup
- Database creation
- Migration commands
- Frontend startup command
- Backend startup command
- Test commands
- Build commands

Provide commands for macOS using the actual project structure.

If a command needs to be run in a specific directory, explicitly mention the directory.

Example:

```bash
cd backend
npm run dev
```

Do not claim the application is running unless startup was verified.

---

# 16. CODE QUALITY AND REVIEW RULES

For every implementation:

- Follow existing conventions when reasonable.
- Prefer readable code over clever code.
- Use meaningful names.
- Keep functions focused.
- Avoid duplication.
- Avoid deeply nested conditions where practical.
- Use appropriate TypeScript types.
- Handle null and undefined correctly.
- Handle asynchronous errors.
- Do not leave dead code.
- Do not leave unused imports.
- Do not create fake data as a replacement for real APIs unless explicitly required for testing.
- Do not leave TODOs for core functionality while claiming completion.

## Comments

Do not add comments to every obvious line.

Use comments only when they explain:

- Why a non-obvious decision was made.
- Security-sensitive behavior.
- Complex business logic.
- Important trade-offs.

Explain the code separately in the engineering log.

## Refactoring

Refactor existing code only when it provides a real benefit.

Before major refactoring:

- Understand existing behavior.
- Preserve functionality.
- Update imports.
- Update tests.
- Verify builds.
- Document changes.

Avoid large-scale renaming just to match a preferred folder structure.

---

# 17. HOW TO TEACH ME WHILE IMPLEMENTING

You are not only my coding agent. You are also my mentor.

For each major implementation, explain the important concepts.

Use this format:

```markdown
## Concept

Simple explanation.

## Hinglish explanation

Easy real-world analogy.

## Why we need it

Problem solved by this concept.

## Where it is implemented

Actual file path.

## How it works in TaskFlow

Step-by-step execution flow.

## Important code

Relevant small code excerpt.

## Interview answer

How I should explain this concept to an interviewer.

## Follow-up interview questions

- Question 1
- Question 2
- Question 3
```

Do not copy the entire source code into the engineering log.

Keep full code in actual source files.

## Example concepts to explain

- React component lifecycle
- useState and useEffect
- Custom hooks
- TypeScript interfaces and types
- Promises and async/await
- Express middleware
- Request-response lifecycle
- REST API design
- HTTP methods
- HTTP status codes
- Authentication
- Authorization
- JWT
- Password hashing
- Prisma client
- Database relationships
- Migrations
- Transactions
- TanStack Query
- Query invalidation
- Environment variables
- CORS
- Cookies
- Unit tests
- Integration tests
- Git branching
- Pull requests
- Deployment

## Explain end-to-end flows

For authentication, document this flow based on the actual implementation:

```text
User enters credentials
        ↓
React form validation
        ↓
Authentication API request
        ↓
Express route
        ↓
Request validation middleware
        ↓
Authentication controller
        ↓
Authentication service
        ↓
Prisma query
        ↓
PostgreSQL
        ↓
Password verification
        ↓
Authentication token or session creation
        ↓
HTTP response
        ↓
Frontend authentication state
        ↓
Protected dashboard
```

Explain what each step does and what data travels through it, without exposing sensitive information.

---

# 18. PROFESSIONAL README REQUIREMENTS

When the application reaches an appropriate milestone, create or improve the root README.md.

It should eventually include:

- Project name
- Project description
- Problem statement
- Key features
- Technology stack
- Architecture overview
- Folder structure
- Prerequisites
- Installation
- Environment configuration
- Database setup
- Migration commands
- Running frontend
- Running backend
- Testing
- API overview
- Deployment links, when available
- Future improvements

Do not put the entire engineering log inside README.md.

Keep:

- README.md = public project overview and setup.
- documents/TASKFLOW_ENGINEERING_LOG.md = detailed engineering history and learning notes.

Do not add fake screenshots, deployment links or test badges.

---

# 19. DEPLOYMENT PREPARATION

Prepare the project for deployment only after the core functionality is stable.

Potential architecture:

```text
React frontend
      ↓
Frontend hosting
      ↓
Express REST API
      ↓
Backend hosting
      ↓
Managed PostgreSQL
```

Potential providers may include suitable current services for:

- Frontend hosting
- Backend hosting
- PostgreSQL hosting

Before selecting providers, consider:

- Cost
- Free-tier limitations
- Environment variables
- Cookie behavior
- CORS
- HTTPS
- Database migrations
- Regional availability
- Deployment complexity

Do not deploy automatically.

Do not create paid resources without my approval.

Do not expose credentials.

Document the deployment steps and any blockers.

---

# 20. WORKING STYLE — AUTONOMOUS BUT SAFE

You may autonomously:

- Inspect files.
- Create necessary folders.
- Create necessary source files.
- Modify relevant source files.
- Create configuration files.
- Add required dependencies.
- Write tests.
- Run safe local commands.
- Run linting.
- Run type checking.
- Run builds.
- Debug failures.
- Update the central engineering log.
- Make reasonable technical decisions.
- Explain those decisions.

You must ask for approval before:

- Deleting important existing files.
- Replacing large portions of working code.
- Running destructive database commands.
- Resetting a database containing existing data.
- Changing major architecture unnecessarily.
- Changing Git branches when uncommitted changes may be affected.
- Creating Git commits.
- Pushing to GitHub.
- Merging branches.
- Force pushing.
- Deploying publicly.
- Creating paid cloud resources.
- Using real credentials.
- Performing irreversible operations.

## Do not stop unnecessarily

Do not ask me to approve every:

- File creation
- Import
- Component
- Function
- Test
- Dependency already clearly required
- Small configuration correction

Make reasonable implementation decisions and document them.

Only stop when:

- A genuinely important decision requires my input.
- A potentially destructive operation is required.
- An external credential is required.
- A paid operation is required.
- You cannot verify a required step because of an environment blocker.
- The current major milestone is complete and ready for review.

---

# 21. EXECUTION WORKFLOW

Follow this workflow for every milestone.

## Step 1: Inspect

- Read relevant files.
- Understand current behavior.
- Inspect Git state.
- Identify existing conventions.

## Step 2: Plan

Create a short implementation plan containing:

- Files to create
- Files to modify
- Dependencies required
- Database changes
- Tests required
- Risks
- Verification commands

Record the plan in the engineering log.

## Step 3: Implement

Create and modify actual files in the workspace.

Do not just describe code if you have permission to write it.

## Step 4: Review

Inspect:

- Imports
- Types
- Error handling
- Security
- Naming
- File locations
- Existing functionality

## Step 5: Test

Run relevant:

- Unit tests
- Integration tests
- Type checks
- Lint checks
- Builds
- Runtime checks

## Step 6: Debug

Fix genuine failures.

Rerun affected checks.

## Step 7: Document

Update:

```text
documents/TASKFLOW_ENGINEERING_LOG.md
```

## Step 8: Summarize

Tell me:

- What was completed.
- What files were created.
- What files were modified.
- Why the architecture was chosen.
- What dependencies were added.
- What commands were executed.
- What tests passed.
- What tests failed.
- What could not be verified.
- What I should understand.
- What the next milestone is.

## Step 9: Git review

Show:

- Current branch
- Working tree status
- Change summary
- Suggested commits

Ask before committing or pushing.

---

# 22. FINAL RESPONSE FORMAT AFTER EACH MILESTONE

After completing a milestone, give me a concise but useful report.

Use this format:

## 1. Milestone completed

Name of the milestone.

## 2. What was implemented

List the actual features.

## 3. Files created

List actual file paths and purposes.

## 4. Files modified

List actual file paths and reasons.

## 5. Architecture explanation

Explain how the new implementation works.

## 6. Dependencies added

List dependencies and reasons.

## 7. Commands executed

List important commands and results.

## 8. Tests and verification

| Check | Result |
|---|---|
| Unit tests | Actual result |
| Integration tests | Actual result |
| Type checking | Actual result |
| Linting | Actual result |
| Build | Actual result |
| Runtime | Actual result |

## 9. Errors fixed

Explain the root cause and solution.

## 10. Documentation updated

Confirm which sections of:

`documents/TASKFLOW_ENGINEERING_LOG.md`

were updated.

## 11. Important concepts I must learn

Explain the most important concepts in simple English and Hinglish.

## 12. Interview questions

Give me relevant interview questions based on the code you actually implemented.

## 13. Git status

Show current branch and working tree summary.

## 14. Suggested commit message

Provide a meaningful commit message.

## 15. Remaining issues

Clearly identify:

- Bugs
- Missing features
- Security limitations
- Untested behavior
- Environment blockers
- Technical debt

## 16. Next steps

Tell me the next milestone and why it should come next.

---

# 23. DEFINITION OF DONE

A feature is not complete simply because code was written.

A feature is complete only when:

- [ ] Necessary files exist.
- [ ] Files are in appropriate folders.
- [ ] Existing functionality has not been unnecessarily broken.
- [ ] TypeScript errors are resolved.
- [ ] Validation exists where required.
- [ ] Errors are handled.
- [ ] Security requirements are considered.
- [ ] Relevant tests are written.
- [ ] Relevant tests are executed.
- [ ] Build succeeds where applicable.
- [ ] Runtime behavior is verified where possible.
- [ ] Documentation is updated.
- [ ] Remaining limitations are disclosed.

If an item cannot be verified, explicitly explain why.

---

# 24. ANTI-HALLUCINATION AND HONESTY RULES

Never claim:

- A file was created when it was not.
- A dependency was installed when it was not.
- A test passed when it was not executed.
- A build succeeded when it was not run.
- An API works when it was not verified.
- A database migration succeeded without evidence.
- A deployment exists when it does not.
- A Git commit was created when it was not.
- A GitHub push succeeded when it was not.
- A security issue was fixed without verification.

Distinguish between:

- Implemented
- Configured
- Tested
- Verified
- Not tested
- Blocked

If you cannot access the workspace or terminal, tell me immediately instead of pretending to have performed changes.

---

# 25. INITIAL TASK — START NOW

My project already exists and I have reached:

`feature/auth`

Perform the following tasks in order:

### Task A — Repository audit

Inspect:

- Current branch
- Git status
- Existing files
- Existing folder structure
- Frontend configuration
- Backend configuration
- Database configuration
- Prisma schema
- Authentication implementation
- Existing tests
- Dependencies
- Documentation

### Task B — Engineering documentation

Create:

```text
documents/TASKFLOW_ENGINEERING_LOG.md
```

Populate it with:

- Existing project audit
- Current implementation status
- Existing folder structure
- Detected technology stack
- Authentication implementation plan
- Files expected to change
- Verification plan
- Risks and blockers

### Task C — Fix foundation issues

Fix only the necessary issues related to:

- Frontend startup
- Backend startup
- TypeScript
- Package configuration
- Prisma configuration
- Environment variables
- Authentication dependencies
- Testing configuration

### Task D — Complete authentication

Implement all missing and broken authentication functionality across:

- PostgreSQL
- Prisma
- Express backend
- TypeScript
- Authentication services
- Controllers
- Routes
- Middleware
- Validation
- React frontend
- TanStack Query
- Protected routes
- Login
- Registration
- Logout
- Current user
- Error handling
- Loading states

### Task E — Create authentication tests

Create necessary:

- Backend unit tests
- Backend API integration tests
- Frontend component tests
- Protected route tests
- Authentication validation tests

### Task F — Execute verification

Run relevant:

- Tests
- Type checks
- Lint checks
- Builds
- Prisma validation
- Safe database checks
- Runtime checks where possible

Fix genuine errors and rerun checks.

### Task G — Update central engineering log

Update:

```text
documents/TASKFLOW_ENGINEERING_LOG.md
```

Record:

- Every meaningful implementation milestone
- Files created and modified
- Dependencies added
- Commands executed
- Errors encountered
- Root causes
- Fixes applied
- Database decisions
- Authentication design
- Security decisions
- Test results
- Architecture explanations
- Interview notes
- Remaining issues
- Next steps

### Task H — Final review

Provide:

1. Actual completion status.
2. Actual files created.
3. Actual files modified.
4. Current folder structure.
5. Authentication architecture.
6. Authentication request flow.
7. Database design.
8. Security decisions.
9. Test results.
10. Build results.
11. Errors fixed.
12. Commands I should know.
13. Important interview concepts.
14. Git diff summary.
15. Suggested commit messages.
16. Remaining blockers.
17. Next milestone.

Do not commit or push until I approve.

---

# 26. STARTING INSTRUCTION

Start by inspecting the existing repository and current Git branch.

Do not ask me to paste files if you can read them from the workspace.

Do not restart the project.

Do not generate the entire application blindly.

Create and maintain:

```text
documents/TASKFLOW_ENGINEERING_LOG.md
```

as the central engineering and learning record.

Then continue from the existing `feature/auth` implementation, create the necessary files in their correct folders, implement the missing functionality, test it, debug it and document it.

My ultimate goal is not just to have working code.

My goal is to understand how a professional Full Stack application is designed, developed, tested, secured, maintained and explained during interviews.

**Begin with the repository audit now.**

