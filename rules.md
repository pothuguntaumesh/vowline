# Vowline Engineering Rules

## Product Rules

- Build for one user first.
- Local-first always.
- No account required.
- No cloud dependency.
- No analytics by default.
- No paywalls.
- No dark patterns.
- No health or medical claims.
- No generic productivity clutter.

## Mandatory Task Flow

Every feature, fix, or design change must move through this thinking flow:

1. Feature thinking: what user problem is this solving?
2. Design thinking: what would the best designer do here?
3. Architecture thinking: where does this belong in the system?
4. Coding: what is the smallest clean implementation?
5. QA thinking: how can this break?
6. User thinking: will this feel obvious without explanation?

Do not skip this flow. If a design needs explanation, it is probably not intuitive enough.

Before making any design choice, check it against `design.md`.

Before making any product choice, check it against `features.md`.

Before making any implementation choice, check it against this file.

## Technical Direction

Vowline is a PWA.

Primary targets:

- iPhone Safari installed to Home Screen.
- Desktop browser for development and backup.
- Offline-capable.

Core stack should favor:

- TypeScript.
- React or another lightweight component model.
- IndexedDB for durable local data.
- CSS custom properties for design tokens.
- Service worker for offline support.
- Static deployment.

Avoid heavy frameworks unless they clearly improve the app.

## Data Rules

All user data must be portable and understandable.

Use explicit models for:

- Timeline.
- Track.
- DayEntry.
- Review.
- Template.
- AppSettings.

Every stored record should include:

- id.
- createdAt.
- updatedAt.

Data must support:

- Export JSON.
- Import JSON.
- Schema versioning.
- Future migrations.

Never store important state only in UI components.

## Privacy Rules

- No login.
- No server storage.
- No third-party trackers.
- No hidden network calls.
- No external analytics.
- No selling or sharing data.
- Import/export should be user-initiated.

If a future feature requires network access, it must be optional and clearly explained.

## UI Rules

- Mobile-first.
- Design for one-handed use.
- Keep controls stable.
- Do not let text overflow.
- Avoid nested cards.
- Avoid generic dashboards.
- Use icons for clear repeated actions.
- Use segmented controls for modes.
- Use toggles for binary settings.
- Use sliders, steppers, or numeric inputs for numeric goals.
- Use menus for option sets.
- Use tabs for primary views.
- Use cards only for repeated items, modals, and framed tools.

Every screen must have:

- One primary visual focus.
- One primary action.
- Clear empty state.
- Clear loaded state.
- Clear error state when needed.

## Design Implementation Rules

- Use design tokens for color, spacing, radius, typography, and shadows.
- Do not hard-code random colors across components.
- Keep dominant background neutral and dark.
- Use accent colors to communicate timeline identity.
- Keep card radius modest.
- Avoid decorative gradient blobs.
- Avoid one-note palettes.
- Support reduced motion.
- Support small screens.
- Test with long names and messy data.

## Interaction Rules

- One tap completes a track for today.
- Second tap undoes when safe.
- Long press or detail button opens edit/detail.
- Destructive actions require confirmation.
- Completion should give immediate visual feedback.
- Undo should be available for recent changes where practical.
- Avoid forcing the user through setup before seeing the app.

## Accessibility Rules

- Maintain strong color contrast.
- Do not rely on color alone to communicate state.
- Provide labels for icon buttons.
- Support keyboard navigation where reasonable.
- Respect reduced motion.
- Touch targets should be comfortable on iPhone.

## Code Rules

- Structure the repo carefully.
- Every folder must have a clear purpose.
- Every file must do what its name says it does.
- Keep components lean, strict, and predictable.
- Use TypeScript strictly.
- Prefer explicit types over vague shapes.
- Separate domain logic from rendering.
- Keep date logic centralized.
- Keep scoring logic centralized.
- Do not scatter business rules across components.
- Prefer pure functions for calculations.
- Use helpers and utilities when logic is reused.
- Reuse functions properly instead of duplicating logic.
- Keep components focused on UI composition.
- Keep domain functions focused on behavior and rules.
- Keep storage code isolated.
- Keep styling tokens centralized.
- Avoid huge files.
- Avoid vague names.
- Avoid clever code.
- Avoid unrelated refactors.
- Avoid premature abstractions, but add abstractions when they remove real duplication or clarify ownership.
- Follow solid software design principles where they apply.
- Use object-oriented patterns only when they make the model clearer; do not force OOP where functional code is simpler.
- Write comments only when absolutely necessary.
- Do not comment obvious code.
- No huge explanatory paragraphs inside code.

Suggested structure:

- src/app
- src/components
- src/domain
- src/storage
- src/styles
- src/templates
- src/utils

## Testing Rules

- Every line of important logic must be tested thoroughly.
- Unit tests are required for domain logic, helpers, utilities, scoring, date math, storage, import/export, and migrations.
- Tests should cover happy paths, edge cases, invalid inputs, empty states, boundary dates, long timelines, and messy user data.
- Components should be tested when they contain state, branching behavior, or user interaction logic.
- Do not rely only on manual testing.
- If code can misbehave, write a test that proves it does not.
- Every bug fix should include a regression test when practical.
- Keep tests clear and close to the behavior they protect.

At minimum, test:

- Timeline day calculations.
- Date boundaries.
- Track scoring.
- Weekly grouping.
- Import/export.
- Storage migrations.
- Track completion toggling.
- Partial completion.
- Avoid-habit scoring.
- Count-goal scoring.
- Time-goal scoring.
- Timeline creation.
- Track creation and editing.
- Archive behavior.
- Empty state behavior.
- Corrupt import handling.

Manual visual checks:

- iPhone narrow viewport.
- Desktop viewport.
- Empty state.
- 7-day timeline.
- 120-day timeline.
- 365-day timeline.
- Many tracks.
- Long track names.

## Performance Rules

- App should launch fast.
- Heatmap should remain smooth for 365-day timelines.
- Avoid expensive re-render loops.
- Keep animations lightweight.
- Do not load large assets unless necessary.
- Work offline after first load.

## Release Rules

Every usable build should include:

- A version number.
- Working local persistence.
- Export/import backup.
- No console errors.
- Installable PWA manifest.
- Offline fallback.

## Philosophy

Vowline should feel hand-crafted.

The code should protect the product's core promise: show the user, beautifully and honestly, whether they are keeping the commitments they chose.
