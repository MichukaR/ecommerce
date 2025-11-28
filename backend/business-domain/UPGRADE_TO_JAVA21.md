Upgrade to Java 21 (LTS) — notes and runbook

Summary
-------
This repository contains three Spring Boot modules (customer, product, order). Each module already set `java.version` to 21 and uses `maven-compiler-plugin` with `<release>${java.version}</release>`.

What I changed (applied to all modules)
--------------------------------------
- Added `maven-enforcer-plugin` (version 3.2.1) to each module's `pom.xml` to enforce the JDK version and fail the build if the runtime is < 21.

Why this helps
---------------
- Ensures CI and local builds run with at least JDK 21 and fail early if not.
- Keeps the compile configuration consistent across modules.

Recommended next steps
----------------------
1. Ensure your developer machines and CI are configured to use JDK 21.
   - GitHub Actions: set `actions/setup-java` to `distribution: temurin` and `java-version: 21`.
   - Docker images: use `eclipse-temurin:21-jdk` or `mcr.microsoft.com/openjdk:21` base images.
2. Build & run tests locally to surface any compatibility or dependency issues:
   - mvn -f backend/business-domain/customer clean verify
   - mvn -f backend/business-domain/product clean verify
   - mvn -f backend/business-domain/order clean verify
3. If you have integration tests or other modules, ensure they are compatible with Spring Boot 3.5.x + JDK 21.

4. Add CI to validate Java 21 builds automatically. A sample GitHub Actions workflow has been added at `.github/workflows/ci-java21.yml` — it sets up Temurin JDK 21 and runs a Maven verify across the repo.

Notes about automation
----------------------
- I attempted to run the project-specific Copilot "Java upgrade" tool, but the account did not have access to that feature. Changes above were applied manually to ensure a safe upgrade path.

If you'd like, I can:
- Add CI workflow templates to pin GitHub Actions to Java 21.
- Attempt a full build run and fix any compile/test issues that appear.
- Help migrate Dockerfiles and cloud build configs to JDK 21 images.
