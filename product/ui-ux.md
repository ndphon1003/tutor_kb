# UI/UX Direction — Modern Education

## Status

Implementation baseline: frontend PR #3 merged the shared style tokens, responsive landing/header/footer and authentication form shell. Own-profile and media forms are also merged (PRs #5–#6). CI passed; browser acceptance, full localization and remaining marketplace screens are unverified.

- **Confirmed:** Tutor Marketplace targets Vietnam and adopts Modern Education as its visual and experience direction (product owner decision, 2026-12-30).
- **Proposed:** The palette, typography, component treatments, responsive behavior and page layouts below are initial MVP design defaults, not individually approved requirements.
- **Implementation:** This document records target design only; frontend implementation and visual acceptance have not been verified.

## Design goals

Create a friendly, modern and trustworthy education marketplace for Vietnamese tutors, students and parents acting as Tutor Seekers. Prioritize finding suitable tutors, understanding their qualifications and initiating connections over decorative effects. Keep the MVP simple to build and maintain.

## Proposed visual system

| Token | Initial value | Usage |
| --- | --- | --- |
| Primary | `#166534` | Primary buttons, links and active navigation |
| Accent | `#22C55E` | Decorative accents; not white-text buttons by default |
| Primary subtle | `#DCFCE7` | Selected states and soft backgrounds |
| Surface | `#FFFFFF` | Cards, forms and panels |
| Background | `#F8FAFC` | Page canvas |
| Text | `#1E293B` | Main text |

- Prefer Be Vietnam Pro or a comparable Vietnamese-capable sans-serif, with system fallback. Verify all Vietnamese diacritics.
- Use a simple 4/8px spacing scale, moderate 8–16px corner radii, subtle borders and restrained shadows.
- Use consistent semantic success, warning and error treatments; do not communicate state with color alone.
- Prefer authentic education-related imagery and consistent line icons; avoid visual clutter, excessive gradients and animation.
- Start with a light theme; dark mode, final brand assets, exact tokens and UI library selection remain TBD.

## Proposed Vietnam-first UX

- Use clear, natural Vietnamese for customer-facing UI by default; additional languages remain TBD.
- Format prices in VND using Vietnamese number formatting and clearly show the agreed rate unit. Use Vietnamese date formatting and local time where applicable.
- Use Vietnamese subject, level and location labels from the approved reference data; preserve online and in-person discovery options.
- Design mobile-first with responsive desktop layouts; avoid horizontal overflow, use readable text, visible focus, meaningful labels and sufficiently large touch targets.
- Aim for WCAG AA contrast, keyboard-accessible interaction and semantic controls; formal conformance targets and browser support remain TBD.
- Provide clear loading, empty, error, validation and success states. Preserve user input on recoverable errors and prevent unintended duplicate submissions.

## Page-level direction (proposed)

| Area | UX direction |
| --- | --- |
| Public landing | Concise Vietnamese value proposition, education imagery and clear sign-in/register or find-tutor CTA; discovery requires authentication |
| Authentication | Simple forms, account-type selection during registration, clear validation and recovery guidance consistent with the approved authentication contract |
| Tutor discovery | Search, relevant filters, tutor cards with approved profile attributes, transparent rate ranges and clear detail CTA; collapsible filters on mobile |
| Tutor details | Profile, teaching subjects/levels, experience, rates, modes, approved sanitized CV and published reviews as permitted; clear connection CTA |
| AI recommendations (post-MVP only) | Lightweight conversational UI, clear loading/failure states and recommended tutor cards; no implication that past conversations are retained |
| Tutor workspace | Profile editing, CV review/approval status, incoming requests and connection history |
| Tutor Seeker workspace | Discovery entry, sent requests, accepted connections and eligible review actions |
| Administrator workspace | Functional tables, filters, forms and approval controls; consistent tokens without marketing decoration |

## Product and privacy boundaries

This direction does not change [confirmed MVP scope](scope.md), [Tutor domain](../domain/tutor.md), [authentication](../api/authentication.md), [AI matching](../domain/ai-matching.md) or [connection rules](../domain/application.md).

- Do not expose tutor discovery to unauthenticated visitors. Public landing CTAs may lead to sign-in.
- Only show eligible approved tutor profiles in discovery; use approved sanitized CV content rather than original private documents.
- Do not reveal protected contact details before the applicable accepted connection. Backend authorization remains authoritative.
- Do not introduce a separate Parent role, paid connection flow, lesson booking, payment or session-management screens through UI design.
- Do not invent reviews, ratings, approval badges or other trust signals unsupported by actual data.

## MVP implementation guidance (proposed)

Use the existing Angular/SCSS architecture. Start with shared design tokens and a small set of genuinely reusable UI primitives: buttons, inputs, select controls, cards, badges, alerts, loading/empty states and responsive layout elements. Keep feature-specific components in their owning features. Follow [frontend conventions](../standards/frontend-conventions.md).

Implement the core user flows before expanding the design system. Verify new or materially changed screens on mobile and desktop, including keyboard navigation, Vietnamese text, validation and asynchronous states. Defer nonessential visual polish and advanced components until core MVP flows work. These guidelines do not waive existing engineering, security or testing rules.

Detailed wireframes, final brand identity, exact breakpoints and component specifications remain TBD.

## Discovery implementation evidence

Frontend PR #8 merged with passing CI. `/tutors` and `/tutors/:id` use Vietnamese labels, structured filters, responsive stacked layout, verification indicator, authenticated detail avatar and sanitized CV download. Connection CTA, review content and certificates remain pending; mobile collapsible filters and browser acceptance are not verified.
