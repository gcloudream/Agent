# Repository Guidelines

## Project Structure & Module Organization
This is a multi-module Maven project (Java 17, Spring Boot, DDD-style layering):
- `ai-agent-station-study-app`: Spring Boot entrypoint (`cn.bugstack.ai.Application`), runtime config, MyBatis XML, and most tests.
- `ai-agent-station-study-trigger`: inbound interfaces (HTTP/jobs).
- `ai-agent-station-study-domain`: domain models and execution/strategy logic.
- `ai-agent-station-study-infrastructure`: DAO, repository adapters, persistence objects.
- `ai-agent-station-study-api`: external service contracts and DTOs.
- `ai-agent-station-study-types`: shared constants/enums/exceptions.
- `docs/dev-ops`: Docker Compose, SQL init/backups, nginx static demo assets.

## Build, Test, and Development Commands
- `mvn clean install -DskipTests`: build all modules quickly (default test skipping is enabled in app module).
- `mvn -pl ai-agent-station-study-app spring-boot:run`: run backend locally.
- `mvn -pl ai-agent-station-study-app test -DskipTests=false`: run tests explicitly.
- `docker compose -f docs/dev-ops/docker-compose-environment.yml up -d`: start local dependencies.
- `cd docs/dev-ops/nginx/html && python -m http.server 8080`: serve demo UI for SSE integration checks.

## Coding Style & Naming Conventions
- Use Java 17, UTF-8, and 4-space indentation.
- Keep packages under `cn.bugstack.ai.<layer>...`.
- Follow existing suffix conventions: `*Controller`, `*Dao`, `*Repository`, `*DTO`, `*VO`, `*Node`.
- Keep MyBatis mapper filenames/data models aligned (example: `ai_client_mapper.xml` <-> DAO/PO names).
- Prefer profile-specific config in `application-dev.yml`, `application-test.yml`, `application-prod.yml`; avoid hardcoding environment values.

## Testing Guidelines
- Frameworks: Spring Boot Test + JUnit; tests live in `ai-agent-station-study-app/src/test/java`.
- Name tests `*Test.java` (required by Surefire include pattern).
- Organize by concern (`test/dao`, `test/domain`, `test/spring/ai`).
- For new features, add at least one focused test for changed domain/service behavior and one integration-style test if data access/API behavior changed.

## Commit & Pull Request Guidelines
- Follow observed commit style: Conventional prefix + concise summary (example: `feat: agent service API and UI integration`).
- Recommended types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`.
- PRs should include:
  - purpose and affected modules,
  - config/SQL changes (with file paths under `docs/dev-ops/...`),
  - test evidence (command + result),
  - screenshots/GIFs when changing `docs/dev-ops/nginx/html` UI behavior.

## Security & Configuration Tips
- Do not commit API keys, tokens, or production credentials to `application*.yml`.
- Keep environment-specific secrets externalized (env vars or deployment config).
- Review SQL scripts before applying to shared databases.
