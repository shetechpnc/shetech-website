# Requirements Document

## Glossary

- **Tenure** — The academic/organizational year period a team served, formatted `YYYY/YY` (e.g. 2026/27). Selects a data folder under `public/assets/team/`.
- **Founding Committee** — A distinct category of members who founded the organization; not a tenure year. Stored under `public/assets/team/founding-committee/`.
- **TeamCard** — The existing React component (`src/app/components/TeamCard.tsx`) rendering a member photo, name, and position.
- **Sort By dropdown** — The existing tenure selector on the Our Teams page.

## Introduction

The SheTech website's Our Teams page currently displays team members grouped by tenure (2024/25, 2025/26, 2026/27) via a "Sort By" dropdown. The organization wants to honor its founding members by adding a **Founding Committee** as a separate, distinct category in that dropdown. It must not be treated as another tenure year; it is its own category with its own members, data, and photos.

## Current State (from code inspection)

- Teams page: `src/app/pages/teams/page.tsx` (client component)
- Data is fetched per tenure from `/assets/team/{tenure-with-dashes}/data.json` (e.g. `/assets/team/2026-27/data.json`)
- Each tenure folder under `public/assets/team/` (`2024-25`, `2025-26`, `2026-27`) contains `data.json` and an `images/` subfolder
- Member shape: `{ name, position, photo, tenure }`
- The page filters members client-side with `member.tenure === selectedTenure`
- Cards are rendered by `src/app/components/TeamCard.tsx` (photo, name in pink, position in gray; framer-motion hover/entrance animation)
- Dropdown options are hardcoded in the page component

## Goals

- Add "Founding Committee" as a separate selectable category in the existing tenure dropdown
- Display founding committee members in cards identical in design to existing team cards
- Keep all founding committee photos and data in a dedicated folder: `public/assets/team/founding-committee/`
- Preserve all existing tenure data, photos, and behavior untouched

## Non-Goals

- Replacing or renaming the existing tenure options
- Changing the TeamCard visual design
- Adding member detail pages, social links, or editing capability
- Any backend or database work (data remains static JSON)

## Requirements

### 1. Founding Committee category in dropdown

**Requirement 1.1:** The system SHALL add a "Founding Committee" option to the existing tenure "Sort By" dropdown on the Our Teams page, presented as a distinct category (e.g. "Founding Committee", not "Tenure Founding Committee").

**Requirement 1.2:** The system SHALL treat "Founding Committee" as a separate category identifier, distinct from the tenure string format `YYYY/YY`, in selection and data-fetching logic.

#### Scenario: Selecting Founding Committee

- **WHEN** the user selects "Founding Committee" in the dropdown
- **THEN** the page displays the founding committee members
- **AND** no tenure-year filter is incorrectly applied to them

#### Scenario: Switching back to a tenure

- **WHEN** the user selects "Founding Committee" and then switches to any tenure (2024/25, 2025/26, 2026/27)
- **THEN** the page displays that tenure's members exactly as it does today
- **AND** switching repeatedly between Founding Committee and tenures causes no errors, stale cards, or broken layout

### 2. Member data and storage

**Requirement 2.1:** The system SHALL store founding committee data in `public/assets/team/founding-committee/data.json` and member photos in `public/assets/team/founding-committee/images/`.

**Requirement 2.2:** Each founding member record SHALL contain `name`, `position`, and `photo` fields. The `position` value SHALL be "Founding Committee Member" (a member's specific founding role, if provided later, must not break the card layout).

**Requirement 2.3:** The system SHALL NOT modify, delete, or relocate any existing tenure data or photographs under `public/assets/team/2024-25/`, `2025-26/`, or `2026-27/`.

#### Scenario: Data file structure

- **WHEN** the Founding Committee option is selected
- **THEN** the page fetches `/assets/team/founding-committee/data.json` and renders each member from it
- **AND** photos resolve from `/assets/team/founding-committee/images/`

### 3. Member card display

**Requirement 3.1:** Each founding committee member card SHALL display the member's photograph, name, and position "Founding Committee Member".

**Requirement 3.2:** Cards SHALL use the existing `TeamCard` component with the same design, layout, styling, animation, and responsive grid behavior (`grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4`).

#### Scenario: Card rendering

- **WHEN** founding committee members are displayed
- **THEN** each card shows the photo (object-cover), name in pink, position in gray, with the same hover and entrance animations as tenure members
- **AND** the responsive grid behaves identically at mobile, tablet, and desktop widths

#### Scenario: Empty or missing data

- **WHEN** the founding committee data file is empty or fetch fails
- **THEN** the page shows a graceful "No members available" style message consistent with the existing empty state

### 4. Data-driven extensibility

**Requirement 4.1:** The selection mechanism SHALL be structured so future categories can be added without hardcoding fetch logic per option (e.g. a mapping of selection value to data source path).

## Open Questions

1. How many founding committee members are there, and do you have their photos ready to add to `public/assets/team/founding-committee/images/`? (I can create the folder and a sample data.json structure; you add photos/names.)
2. Should "Founding Committee" appear first or last in the dropdown order?
