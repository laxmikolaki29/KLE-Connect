# KLE Connect x Krung Travel Editorial Design Reskin

A complete UI reskin of the KLE Connect campus events & placement portal, applying the high-end editorial design language, typography (Urbanist & Gilda Display), warm sunset peach/mauve color palette (`#f7d9c6`), custom cursor, and cinematic layout patterns from the Krung Travel reference while retaining all original student, professor, principal, and main admin roles, placement drives, event registrations, and approval workflows.

## User Review & Critical Decisions

> [!IMPORTANT]
> This upgrade maintains 100% of KLE Connect's functional capabilities (campus event management, team/individual registrations, placement drives for semesters 5/6, approval workflows, and role switching) while transforming the visual presentation into a stunning editorial cinematic experience.

- **Confirmed Aesthetic Direction**: Warm sunset peach & mauve gradient background (`#f7d9c6` to `#fbe7da` to `#fdf0e7`), paired with Urbanist for UI text and Gilda Display for elegant high-contrast serif headings.
- **Interactive Custom Cursor**: Soft circular pointer that expands over clickable elements and transforms into a dark hollow ring on click.
- **Glassmorphic Navigation**: Fixed 74px header with backdrop blur, smooth solidifying on scroll, and clean editorial branding.

## 1. Overview & Core Concept

- **What It Does**: Transforms KLE Connect into an editorial-grade campus portal where students, faculty, and administrators experience campus recruitment drives, technical symposia, cultural fests, and placement milestones presented with cinematic hero headers, layered frosted-glass cards, and smooth micro-interactions.
- **Target Audience / Persona**: Students exploring placement drives and campus events; Professors and Principals reviewing and approving student registrations; Administrators managing institutional schedules.
- **Key Value**: Elevates campus engagement by replacing standard UI templates with a luxurious, immersive editorial travel/lifestyle aesthetic.

## 2. User Experience & Visual Design

- **Key User Flows**:
  1. Landing page with cinematic 3-slide hero featuring drifting volumetric clouds, frosted metal title gradients, and a gorgeous search & filter bar.
  2. Role selection and secure role-based portals (Student Dashboard, Professor Approval Hub, Principal Oversight, Main Admin Controls).
  3. Interactive Event & Placement Card Grids with shared-element detail views, badge indicators, and instant registration/approval actions.
- **Visual Identity & Theme**:
  - *Aesthetic Direction*: Cinematic editorial travel magazine meets elite academic campus portal.
  - *Color Palette & Mood*:
    - Background: Solid peach `#f7d9c6` blending seamlessly down to `#fbe7da` and `#fdf0e7`.
    - Ink Text: `#1d1a1c` (primary), `#5c5156` (muted), `#8a7f83` (light muted).
    - Accents: `#f39419` (warm orange for actions), `#f7c325` (star yellow), `#ff4d5e` (badge red).
  - *Typography & Hierarchy*: Urbanist (300-800) for clean sans-serif UI and giant hero headers; Gilda Display for high-contrast serif section titles and event names.
- **Interactive Feedback & Motion**: Smooth CSS cubic-bezier transitions (`--ease: cubic-bezier(.65,0,.35,1)`), custom cursor expansion on hover, glassmorphism backdrop blur on scroll, and instant toast alerts on registration/approval actions.

## 3. Key Product Decisions & Trade-Offs

- **Decision 1**: Preserve All Role Permissions & State
  - *Chosen Approach*: Keep existing mock data and state management for student registrations, professor endorsements, principal approvals, and placement tiers.
  - *Why*: Ensures zero regression in the robust campus workflow logic while delivering a stunning visual transformation.
- **Decision 2**: Adopt CSS Variables & Tailwind Integration for Peach Palette
  - *Chosen Approach*: Inject custom CSS variables and utility classes matching the exact color stops, font families, and cursor states from the reference.
  - *Why*: Guarantees pixel-perfect fidelity to the requested editorial style without breaking responsive layouts.

## 4. Technical Architecture & Data Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                       KLE Connect App                       │
│  (src/App.tsx & Role State: Student / Prof / Prin / Admin)  │
└──────────────────────────────┬──────────────────────────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         ▼                     ▼                     ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ Custom Cursor &  │  │ Cinematic Hero & │  │ Role Dashboards  │
│ Glass Nav Header │  │ Editorial Search │  │ & Detailed Cards │
└──────────────────┘  └──────────────────┘  └──────────────────┘
```

- **Data Model & State**: Local React state augmented with persistent localStorage fallback for user roles, event registrations, placement drive applications, and approval logs.
- **Component & View Mapping**:
  - `Navbar.tsx`: Glassmorphic sticky header with scroll detection.
  - `CinematicHero.tsx`: Three-slide immersive hero with frosted text gradients and discovery pills.
  - `StudentDashboard.tsx`: Editorial card grid for events and placements with quick registration modal.
  - `ProfessorDashboard.tsx` / `PrincipalDashboard.tsx` / `MainAdminDashboard.tsx`: Approval queues styled with refined table and card components.
