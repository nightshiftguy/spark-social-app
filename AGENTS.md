# Project guidance for AI coding agents

## Project structure
- This is a small full-stack social app: React and Vite live in `frontend/`; Spring Boot and Java live in `backend/`.
- The backend uses PostgreSQL, Redis, Flyway, Spring Security with JWTs, and Cloudinary for image storage.
- Frontend API requests use the configured `VITE_API_URL`, which includes the `/api/v1/` prefix.

## Make changes in the existing style
- Keep changes focused on the requested feature; avoid unrelated refactors and new dependencies unless necessary.
- Backend features are organized by domain package (for example `post/`, `comment/`, and `reaction/`). Follow nearby controller, service, repository, DTO, and mapper patterns.
- Keep persistence entities separate from API request/response DTOs. Validate incoming data and enforce ownership/authorization in backend services.
- Add database changes as new Flyway migrations. Hibernate schema generation is disabled; do not edit an old migration to change an existing database.
- Follow the existing React component, page, CSS, and React Router patterns. Reuse the shared API hook where it fits.
- Never put credentials or production secrets in source code. Use environment variables and keep `.env` files out of commits.

## Verify changes
- Frontend checks are defined in `frontend/package.json` (`npm run lint`, `npm run test`, and `npm run build`).
- Backend formatting and tests use Maven in `backend/`; CI also validates and runs Flyway migrations.
- Run the smallest relevant checks for a change when practical. If a check cannot run because a service or environment variable is missing, report that rather than implying it passed.
- Add focused tests for new behavior, especially authorization, validation, and error cases. Do not treat the currently minimal test suite as evidence that behavior is fully covered.
