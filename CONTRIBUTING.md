# Contributing to Notes App

Thanks for your interest in contributing! This guide will help you get started.

---

## Table of Contents

- [Getting Started](#getting-started)
- [Contribution Levels](#contribution-levels)
- [How to Contribute](#how-to-contribute)
- [Reporting Errors & Bugs](#reporting-errors--bugs)
- [Pull Request Guidelines](#pull-request-guidelines)
- [Code Style](#code-style)

---

## Getting Started

1. **Fork** the repository
2. **Clone** your fork:
   ```bash
   git clone https://github.com/<your-username>/crate.git
   cd crate
   ```
3. **Set up the project:**
   ```bash
   # Frontend
   cd Crate/frontend
   npm install
   npm run dev

   # Backend — run via your IDE or:
   ./mvnw spring-boot:run
   ```
4. Create a new branch for your changes:
   ```bash
   git checkout -b feat/your-feature-name
   ```

---

## Contribution Levels

Issues are tagged by difficulty. Pick a level that matches your comfort zone.

### 🟢 Easy
> Good for first-time contributors. No deep knowledge of the codebase needed.

- Fix typos or improve wording in UI labels, tooltips, or README
- Add missing alt text or aria labels for accessibility
- Update button styles using existing Tailwind classes
- Fix a broken link in docs

**Labels:** `good first issue`, `documentation`, `ui`

---

### 🟡 Medium
> Requires reading existing code and understanding component structure.

- Add form validation (e.g. empty note title, max character limit)
- Improve error messages shown to the user on API failures
- Add a loading spinner while notes are being fetched
- Implement a character counter on the note editor
- Add a confirmation dialog before deleting a note

**Labels:** `help wanted`, `frontend`, `enhancement`

---

### 🔴 Hard
> Involves backend changes or cross-stack work. Requires understanding of Spring Boot + React flow.

- Add note search/filter by keyword
- Implement note categories or tags (frontend + backend)
- Add pagination to the notes list
- Implement note pinning with persistent state in MongoDB
- Add user profile update (username/password change)

**Labels:** `backend`, `fullstack`, `feature`

---

### ⚫ Very Hard
> Architectural or security-level changes. Requires strong understanding of the full stack.

- Implement JWT refresh token rotation
- Add role-based access control (admin vs regular user)
- Migrate from REST to WebSocket for real-time note sync
- Add end-to-end encryption for note content
- Set up CI/CD pipeline with GitHub Actions (build, test, deploy)

**Labels:** `security`, `architecture`, `advanced`

---

## How to Contribute

- Browse open [Issues](../../issues) and pick one tagged `good first issue` or `help wanted`
- Comment on the issue to get it assigned before starting work
- Keep PRs focused — one feature or fix per PR
- Write clear commit messages:
  ```
  feat: add note pinning feature
  fix: resolve login redirect loop
  docs: update setup instructions
  ```

---

## Reporting Errors & Bugs

Found a bug? Please [open an issue](../../issues/new?template=bug_report.md) and include:

- A clear description of the error
- Steps to reproduce
- Expected vs actual behavior
- Screenshots or error logs if available
- Environment details (OS, browser, Node/Java version)

**Common errors and fixes:**

| Error | Likely Cause | Fix |
|-------|-------------|-----|
| `CORS error` on API call | Backend not running or wrong port | Ensure Spring Boot is running on `localhost:8080` |
| `npm ERR! missing script: dev` | Wrong directory | Run `npm run dev` from inside `frontend/` |
| `MongoServerError: connect ECONNREFUSED` | MongoDB not running | Start MongoDB locally or check your connection URI |
| `401 Unauthorized` | Missing/expired token | Re-login or check JWT config in backend |
| `Port 8080 already in use` | Another process on the port | Kill the process: `lsof -ti:8080 \| xargs kill` |

---

## Pull Request Guidelines

- Target the `main` branch unless told otherwise
- Ensure the app builds and runs before submitting
- Link the related issue in your PR description: `Closes #<issue-number>`
- Be responsive to review feedback

---

## Code Style

- **Frontend**: Follow existing React component structure; use Tailwind utility classes
- **Backend**: Follow standard Spring Boot conventions; use meaningful variable names
- No commented-out dead code in PRs

---

For questions, open a [Discussion](../../discussions) or drop a comment on the relevant issue.
