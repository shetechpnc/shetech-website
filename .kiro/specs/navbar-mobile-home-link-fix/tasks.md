# Implementation Plan

## Overview

This plan fixes the missing Home link in the mobile hamburger menu of `src/app/components/Navbar.tsx` in the SheTech website. It follows the exploratory bugfix workflow: confirm the defect on unfixed code, record a preservation baseline, add the single Home anchor element as the first mobile menu item, then re-verify both the fix and the preserved behavior. All verification is manual/browser-based (the project has no test suite), with a type/lint check at the end.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": "wave1", "tasks": ["1", "2"], "dependsOn": [] },
    { "id": "wave2", "tasks": ["3.1"], "dependsOn": ["wave1"] },
    { "id": "wave3", "tasks": ["3.2", "3.3"], "dependsOn": ["wave2"] },
    { "id": "wave4", "tasks": ["4"], "dependsOn": ["wave3"] }
  ]
}
```

- Tasks 1 (explore/confirm bug) and 2 (preservation baseline) are independent of each other but both must complete before 3.1.
- 3.2 and 3.3 depend on 3.1 and must run in that order.
- 4 depends on all prior tasks.

## Tasks

All tasks below operate on `src/app/components/Navbar.tsx` in the workspace root.

- [ ] 1. Write bug condition exploration test (manual, BEFORE fix)
  - **Property 1: Bug Condition** - Mobile Menu Home Link Present and Functional
  - **CRITICAL**: Perform this check on UNFIXED code — the observed failure confirms the bug exists
  - **DO NOT fix the code or the check when the defect shows**
  - **GOAL**: Confirm the bug condition (mobile viewport + menu open + no Home entry) and document the counterexample
  - **Scoped approach**: The bug is deterministic (missing element), so scope to the concrete case: mobile viewport, menu open
  - Steps:
    - Ask the user to run `npm run dev` manually in a terminal (do not run it as an agent — it is a long-running process)
    - Open http://localhost:3000 in a browser with mobile emulation (DevTools device toolbar, e.g. 375px width) or a real phone browser
    - Tap the ☰ hamburger button to open the mobile menu
    - Record the menu contents and the first entry
    - **EXPECTED OUTCOME**: The menu shows only Events, FAQ, Gallery, Our Teams; the first entry is Events and no Home link exists (defect confirmed)
    - Repeat from a non-home page (e.g. tap Events) and confirm there is no way to return to the homepage from the mobile menu (defect confirmed)
    - At desktop width (≥768px), confirm Home, Events, FAQ, Gallery, Our Teams render with Home first (correct; confirms the desktop/mobile asymmetry)
    - Document the counterexample: "mobile menu open → first item is Events, no Home entry (expected: Home first with href='/')"
  - _Requirements: 1.1, 1.2_

- [ ] 2. Write preservation checks (manual, BEFORE fix)
  - **Property 2: Preservation** - Desktop and Existing Mobile Behavior Unchanged
  - **IMPORTANT**: Follow observation-first methodology — observe and record this baseline behavior on UNFIXED code so it can be re-verified identically after the fix
  - Steps (mobile viewport, menu open):
    - Tap Events, FAQ, Gallery, Our Teams in turn; on the homepage each scrolls to its section and the menu closes; note the observed behavior of each
    - Tap the ☰ toggle repeatedly; the menu opens and closes each time
    - Note that each mobile link uses the styling `block hover:text-[#DD47A3] transition` and the container uses `md:hidden px-4 pb-4 space-y-2 bg-white shadow text-[#333333] text-base`
  - Steps (desktop viewport, ≥768px):
    - Confirm the desktop nav renders exactly five links in order: Home, Events, FAQ, Gallery, Our Teams
    - On the homepage, click the desktop Home link: the page smooth-scrolls to top (no reload)
    - From a non-home page, click the desktop Home link: the browser navigates to "/"
    - **EXPECTED OUTCOME**: All baseline observations recorded and passing on UNFIXED code (this is the behavior that must be identical after the fix)
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 3. Fix for missing Home link in the mobile hamburger menu

  - [ ] 3.1 Implement the fix in src/app/components/Navbar.tsx
    - Inside the `{isOpen && (...)}` mobile menu block, insert a single new `<a>` element as the FIRST child of the container div, immediately before the Events anchor
    - Use `href="/"`, label text `Home`, and `className="block hover:text-[#DD47A3] transition"` (identical to sibling mobile links)
    - onClick semantics:
      - always call `setIsOpen(false)` (call it first)
      - if `pathname === "/"`: `e.preventDefault()` and `window.scrollTo({ top: 0, behavior: "smooth" })`
      - if `pathname !== "/"`: do not prevent default, so the `href="/"` navigation runs
    - Suggested JSX:
      ```tsx
      <a
        href="/"
        onClick={(e) => {
          setIsOpen(false);
          if (pathname === "/") {
            e.preventDefault();
            window.scrollTo({ top: 0, behavior: "smooth" });
          }
        }}
        className="block hover:text-[#DD47A3] transition"
      >
        Home
      </a>
      ```
    - Make NO other changes: desktop block, `scrollTo` helper, logo, toggle button, imports, and styling stay untouched; no new dependencies; no unrelated refactors
    - _Bug_Condition: isBugCondition(state) — viewport = "mobile" AND isOpen AND NOT mobileMenuContainsHomeLink()_
    - _Expected_Behavior: firstMobileMenuItem = "Home" (href "/"), click closes menu; on "/" prevents default and smooth-scrolls to top; off "/" navigates to "/"_
    - _Preservation: Preservation Requirements — desktop nav, other mobile links, toggle, and all styling unchanged_
    - _Requirements: 2.1, 2.2, 2.3, 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 3.2 Verify bug condition is resolved
    - **Property 1: Expected Behavior** - Mobile Menu Home Link Present and Functional
    - **IMPORTANT**: Re-run the SAME manual checks from task 1 against the fixed code — do not invent new checks
    - Ensure the user's `npm run dev` server has hot-reloaded the change (or ask them to restart it)
    - Steps (mobile viewport):
      - Open the mobile menu: **Home appears as the first item, before Events**, with the same styling as the other links (block display, pink hover #DD47A3, transition)
      - On the homepage ("/"), tap Home: the menu closes and the page smooth-scrolls to the top; the page does NOT reload
      - From a non-home page, open the menu and tap Home: the app navigates to "/" (menu closes / component unmounts)
    - **EXPECTED OUTCOME**: All checks PASS (confirms the bug is fixed)
    - _Requirements: 2.1, 2.2, 2.3_

  - [ ] 3.3 Verify preservation checks still pass
    - **Property 2: Preservation** - Desktop and Existing Mobile Behavior Unchanged
    - **IMPORTANT**: Re-run the SAME checks recorded in task 2 — do not invent new checks; compare against the baseline observations
    - Steps (mobile viewport): tap Events, FAQ, Gallery, Our Teams in turn — same scroll/close behavior as baseline; toggle ☰ repeatedly — opens/closes; container and link styling unchanged; the new Home item visually matches its siblings
    - Steps (desktop viewport): desktop nav still shows exactly Home, Events, FAQ, Gallery, Our Teams in order; desktop Home click on homepage smooth-scrolls to top; desktop Home click off-homepage navigates to "/"
    - Also run `npx tsc --noEmit` (or the project's lint: `npm run lint`) to confirm no type/syntax errors were introduced
    - **EXPECTED OUTCOME**: All checks PASS (confirms no regressions)
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 4. Checkpoint - Ensure all checks pass
  - Re-confirm every check from tasks 3.2 and 3.3 in one final pass
  - Confirm `git diff` (or reviewing the file) shows only the single added `<a>` element inside the mobile menu block in `src/app/components/Navbar.tsx`
  - Ask the user if any check fails or questions arise

## Notes

- The dev server (`npm run dev`) is long-running and must be started manually by the user in a separate terminal; never run it as part of an automated task.
- The change is a single additive JSX element; no unrelated refactors, no new dependencies, no changes to the desktop block, `scrollTo` helper, toggle, or styling.
- Requirements references map to bugfix.md: 1.x = current defective behavior, 2.x = expected behavior, 3.x = unchanged/preservation behavior.
