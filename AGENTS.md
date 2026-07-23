# AGENTS.md

## Repository Purpose

This repository is the Java and Spring Boot replacement for an existing Python and FastAPI analytics backend. Migrate the API progressively while preserving the successful HTTP and JSON contracts used by the existing Plotly frontend.

This is a SQL-first, read-only analytics API. It is not a CRUD application.

## Repository Locations

- Source Python/FastAPI repository (`olist-eda-dashboard`): `/home/kebo/python/olist-migration/olist-eda-dashboard`
- Target Java/Spring Boot repository (`olist-eda-dashboard-spring`): `/home/kebo/python/olist-migration/olist-eda-dashboard-spring`
- Source backend architecture reference: `/home/kebo/python/olist-migration/olist-eda-dashboard/docs/backend-architecture.md`
- Source SQLite database for local parity testing: `/home/kebo/python/olist-migration/olist-eda-dashboard/data/olist.sqlite`

Treat `olist-eda-dashboard` as a read-only reference unless the user explicitly requests changes there. Do not modify its `frontend/` submodule. Make migration changes only in `olist-eda-dashboard-spring`.

## Required Context Before Coding

Before implementing a task:

1. Read this file completely.
2. Read `TODO.md` when it exists and identify the current milestone and its acceptance criteria.
3. Read the source `docs/backend-architecture.md`.
4. Inspect the corresponding Python route, database wrapper, SQL query, and utility function before porting an endpoint.
5. Check the target worktree and preserve unrelated user changes.

Work on one milestone or explicitly requested subset at a time. Do not start Future Goals merely because the main milestone is complete.

## Technology Constraints

- Use Java 26.
- Use Apache Maven 3.9.16 and commit the Maven Wrapper once the project is scaffolded.
- Use a stable Spring Boot 4.1.x release compatible with Java 26 unless the user approves a different version.
- Use Spring MVC for HTTP endpoints.
- Use Spring JDBC, preferably `NamedParameterJdbcTemplate`, for database access.
- Use the SQLite JDBC driver and retain SQLite for the main migration.
- Use Jackson and typed Java records or DTOs for public response contracts.
- Use JUnit 5, AssertJ, and Spring MVC test support.
- Do not introduce JPA/Hibernate or model the analytics database as an entity graph.
- Keep SQL in clearly named files under `src/main/resources/sql/` unless the established target structure specifies otherwise.

Prefer a layered package structure with configuration, controller, service, repository, and DTO/response packages. Controllers should handle HTTP concerns, repositories should execute SQL, and services should perform deterministic data shaping.

## Contract-Preserving Migration Rules

- Preserve existing endpoint paths and HTTP methods.
- Preserve successful JSON field names, orientations, array shapes, ordering, labels, and null behavior unless a change is explicitly approved.
- Preserve SQLite date and `JULIANDAY` semantics and validate floating-point results with documented tolerances.
- Do not optimize or rewrite a source query until its port passes parity tests.
- Do not silently fix ambiguous or broken Python behavior. Document the issue in `TODO.md` and obtain or follow an explicit decision.
- Use explicit configuration for the SQLite path and CORS origins. Do not rely on the process working directory.
- Do not hardcode the absolute source database path as a production default. It may be used by a local parity-test profile.
- Standardize Java-side exception handling, but document any intentional difference from FastAPI's current error responses.

The current API uses several response forms that must be modeled deliberately:

- Column-oriented objects: `Map<String, List<?>>` or typed equivalents.
- Split/matrix responses: an object containing `index`, `columns`, and `data`.
- Record-oriented responses: arrays of typed row objects.
- Chart-specific objects with renamed array fields.

## Category Weights Decision

`GET /api/categories/weights` must port the Python implementation that **filters outliers**. The unfiltered duplicate route is not the migration target.

Preserve these semantics:

- Query non-null raw product category names and weights using the source `product_weights` query behavior.
- Select the five categories with the greatest occurrence counts.
- Filter each category independently.
- Compute the arithmetic mean and pandas-equivalent sample standard deviation (`ddof=1`).
- Retain weights in the inclusive interval `mean +/- 0.8 * sampleStandardDeviation`.
- Retain a category's value when a sample standard deviation cannot be computed, matching the effective pandas behavior for a one-value group.
- Preserve repeated observations produced by the source `order_items` join.
- Return an object keyed by raw category name, with an array of filtered weights for each category.

Add focused tests for category selection, repeated values, one-value groups, inclusive boundary values, and values outside both bounds. Confirm tie ordering against the captured FastAPI contract rather than inventing a new order.

## Initial Migration Scope

Prioritize endpoints that require direct SQL mapping, light formatting, or deterministic reshaping. Follow the exact milestone ordering in `TODO.md` once it is created.

The main refactor may include straightforward transformations such as title-casing, rounding, pivots, matrix construction, grouped IQR filtering, and the category-weight filtering defined above. Test these transformations independently.

## Non-Goals For The Main Refactor

Do not implement these as part of the initial migration:

- LOWESS delivery trend calculations and `GET /api/delivery/trend`.
- Sales regression and `GET /api/sales/regression`.
- Sales forecasting and `GET /api/sales/forecast`.
- Python demonstrations based on `numpy.polyfit` or `numpy.poly1d`.
- Missing or currently broken RFM and daily-shipping-average behavior until their intended contracts are defined.
- Database-engine or schema migration.
- Frontend redesign or Plotly chart changes.
- Authentication, authorization, caching, native-image work, or unrelated platform expansion.

Record the deferred statistical endpoints and experiments under `Future Goals` in `TODO.md`. Do not add placeholder implementations that could be mistaken for feature-complete endpoints unless the user explicitly requests them.

## Testing And Acceptance

Every migrated endpoint should have tests proportional to its behavior:

- Repository integration tests for SQL execution and row mapping against SQLite.
- Service unit tests for transformations, ordering, filtering, labels, rounding, and edge cases.
- Controller tests for route, status, content type, and complete JSON structure.
- Cross-backend parity checks using the same Olist database for representative and edge-case responses.

Compare JSON semantically. Use explicit tolerances for floating-point values, but require exact field names, array lengths, category/date ordering, labels, and matrix dimensions.

Before marking a `TODO.md` task or milestone complete:

1. Run `./mvnw test`.
2. Run any milestone-specific parity or integration checks.
3. Verify every listed acceptance criterion.
4. Update documentation when behavior or an approved divergence is discovered.

Do not mark work complete merely because it compiles or an endpoint returns HTTP 200.

## Worktree And Change Discipline

- Keep changes focused on the active milestone.
- Do not overwrite or discard unrelated edits.
- Do not edit generated build output or commit secrets, local database files, IDE state, or machine-specific configuration.
- Use environment-backed configuration and provide safe example values where needed.
- Keep the source Python repository available until all in-scope endpoints pass parity testing and the user approves cutover.
