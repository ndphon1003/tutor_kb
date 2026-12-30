# Frontend Conventions

## Status

**Confirmed:** `tutor-frontend` currently resolves Angular Core, CLI, and SSR to 22.2.2; TypeScript to 6.0.3; RxJS to 7.8.2; and Vitest to 5.0.4. It uses SCSS and a hybrid feature-based structure of `core`, `shared`, `layouts`, and `features`.

The project declares npm 11.12.1 and Node.js 24.15.0. Angular server output and client hydration are configured. `/account` is client-rendered; the wildcard route is prerendered. See [Frontend architecture](../architecture/frontend.md).

## Placement rules

- Keep feature-specific services, models, and state inside their feature where appropriate.
- Use `shared` for genuinely reusable cross-feature code.
- Use `core` for application-wide infrastructure and singleton concerns.
- Use `layouts` for page shells and layout composition.
- Verify the current source tree before choosing a concrete path.
- Treat empty feature, shared, or route directories as scaffolding, not implemented product functionality.

## Verified current patterns

- Current components and layouts use standalone Angular configuration.
- Current top-level page composition uses lazy `loadComponent` routes.
- Current authentication state uses Angular Signals.
- Current route guards and HTTP interceptors use functional APIs.
- Vitest is the configured unit-test dependency and Angular's unit-test builder is enabled.

These observations describe the current implementation. The rules below establish accepted defaults for new and materially changed code; they do not require migrating existing unaffected features.

## Working rules

- Preserve SSR/SSG compatibility when changing browser-dependent behavior.
- Keep browser-only APIs behind platform checks or browser-safe services.
- Do not infer API payloads or business rules; use verified contracts and domain documentation.
- Update this KB when a new cross-feature convention becomes accepted.

## Engineering standards v1.0 — confirmed

Apply to new and materially changed code. MUST denotes a requirement; SHOULD is the default with justified exceptions; MAY is optional. See [agent engineering rules](https://github.com/ndphon1003/tutor_agent/blob/main/rules/engineering.md) and [testing](testing.md).

### Naming

- **FE-N01 (MUST):** Use kebab-case files, PascalCase types/classes, camelCase members and variables, UPPER_SNAKE_CASE named constants where appropriate. Use meaningful domain names and plural collection names.
- **FE-N02 (SHOULD):** Keep existing Angular file style: `category-list.ts`, `category-page.ts`, `category.service.ts`, `category.model.ts`, `category.guard.ts`, `category.store.ts` and matching `.spec.ts`. Use role suffixes for service/store/page classes and existing `app-` selectors. Use an Observable `# Frontend Conventions

## Status

**Confirmed:** `tutor-frontend` currently resolves Angular Core, CLI, and SSR to 22.2.2; TypeScript to 6.0.3; RxJS to 7.8.2; and Vitest to 5.0.4. It uses SCSS and a hybrid feature-based structure of `core`, `shared`, `layouts`, and `features`.

The project declares npm 11.12.1 and Node.js 24.15.0. Angular server output and client hydration are configured. `/account` is client-rendered; the wildcard route is prerendered. See [Frontend architecture](../architecture/frontend.md).

## Placement rules

- Keep feature-specific services, models, and state inside their feature where appropriate.
- Use `shared` for genuinely reusable cross-feature code.
- Use `core` for application-wide infrastructure and singleton concerns.
- Use `layouts` for page shells and layout composition.
- Verify the current source tree before choosing a concrete path.
- Treat empty feature, shared, or route directories as scaffolding, not implemented product functionality.

## Verified current patterns

- Current components and layouts use standalone Angular configuration.
- Current top-level page composition uses lazy `loadComponent` routes.
- Current authentication state uses Angular Signals.
- Current route guards and HTTP interceptors use functional APIs.
- Vitest is the configured unit-test dependency and Angular's unit-test builder is enabled.

These observations describe the current implementation. The rules below establish accepted defaults for new and materially changed code; they do not require migrating existing unaffected features.

## Working rules

- Preserve SSR/SSG compatibility when changing browser-dependent behavior.
- Keep browser-only APIs behind platform checks or browser-safe services.
- Do not infer API payloads or business rules; use verified contracts and domain documentation.
- Update this KB when a new cross-feature convention becomes accepted.

 suffix where it aids clarity; signals use ordinary camelCase. Do not mass-rename legacy files.

### Architecture

- **FE-01 (MUST):** Keep feature-specific code in its owning feature.
- **FE-02 (MUST):** Shared code must not depend on feature internals; core infrastructure must not depend on feature or layout implementation.
- **FE-03 (SHOULD):** Keep components focused on rendering, interaction and presentation state; extract reusable or complex application logic when justified.
- **FE-04 (MUST):** Encapsulate HTTP communication in appropriate services; do not duplicate API request logic across components.
- **FE-05 (MUST):** Respect feature ownership and stable boundaries; avoid cross-feature internal imports and circular dependencies.
- **FE-06 (SHOULD):** Prefer standalone components and existing functional Angular APIs for new code.
- **FE-07 (SHOULD):** Prefer Signals for synchronous UI/state derivation when appropriate; do not duplicate derived state.
- **FE-08 (SHOULD):** Use RxJS for asynchronous streams where appropriate; Promise interop is allowed when justified.
- **FE-09 (MUST):** Preserve SSR, prerendering and hydration compatibility. Guard browser-only APIs and do not leak authenticated state across server requests.

### Code quality and UI

- **FE-10 (MUST):** Use precise TypeScript types; avoid explicit any except justified interop boundaries and narrow unknown values.
- **FE-11 (MUST):** Do not suppress compiler errors through unsafe casts, non-null assertions or disabling type checks without a verified invariant and rationale.
- **FE-12 (MUST):** Expose read-only state where consumers should not mutate it; keep state transitions in the owner.
- **FE-13 (MUST):** Manage subscription lifetime (e.g. async pipe, takeUntilDestroyed, or finite streams); handle cancellation/stale responses where applicable.
- **FE-14 (SHOULD):** Avoid nested subscriptions; use appropriate composition operators or explicit async flow.
- **FE-15 (SHOULD):** Keep templates declarative; move complex logic to tested component/service functions.
- **FE-16 (MUST):** Cover applicable loading, empty, success and error states for user-visible async flows.
- **FE-17 (MUST):** Prevent unintended duplicate submissions; server-side integrity remains authoritative.
- **FE-18 (MUST):** Do not automatically retry business writes without approved idempotency semantics.
- **FE-19 (MUST):** Use established configuration for environment-specific values; no client-side secrets.
- **FE-20 (MUST):** Follow the confirmed authentication storage and transport policy; never persist credentials in prohibited storage.
- **FE-21 (SHOULD):** Support responsive layouts, keyboard access, semantic controls, accessible labels and visible focus; do not regress existing accessibility.
- **FE-22 (MUST):** Follow the existing Prettier configuration for changed code; run applicable configured checks. Do not format unrelated files.

## To be defined

- Routing, guard, and resolver conventions beyond the current scaffold
- Forms and validation
- Detailed styling, theming, and responsive design (see [UI/UX direction](../product/ui-ux.md) for confirmed visual direction and proposed defaults)
- Accessibility and browser support targets
- Long-term SSR, prerendering, client-rendering, and hydration rules
- Additional linting/static analysis tooling beyond existing Prettier configuration
- Additional unit, component, SSR, accessibility and end-to-end test requirements beyond [current CI gates](testing.md)
- Framework and dependency upgrade policy

