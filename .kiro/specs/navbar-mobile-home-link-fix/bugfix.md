# Bugfix Requirements Document

## Introduction

On the SheTech website, the "Home" navigation link is present in the desktop navigation bar but is missing from the mobile hamburger menu. Mobile users therefore cannot navigate to the homepage or scroll to the top of the homepage from the mobile menu. This bugfix adds a Home link to the mobile navigation menu in `src/app/components/Navbar.tsx` while preserving all existing desktop behavior and mobile menu styling.

## Bug Analysis

### Current Behavior (Defect)

1.1 WHEN the mobile menu is opened (isOpen is true) THEN the system displays only Events, FAQ, Gallery, and Our Teams, with no Home entry.
1.2 WHEN a mobile user wants to return to the homepage from the mobile menu THEN the system provides no way to do so via a Home link, unlike the desktop navigation.

### Expected Behavior (Correct)

2.1 WHEN the mobile menu is open THEN the system SHALL display a Home link as the first item, before Events, styled with the existing mobile menu link classes (`block hover:text-[#DD47A3] transition`).
2.2 WHEN the Home link is clicked on mobile and the current pathname is not "/" THEN the system SHALL navigate to "/" and close the mobile menu (`setIsOpen(false)`).
2.3 WHEN the Home link is clicked on mobile and the current pathname is "/" THEN the system SHALL prevent the default anchor navigation, smooth-scroll to the top of the page, and close the mobile menu.

### Unchanged Behavior (Regression Prevention)

3.1 WHEN the viewport is desktop width (md and above) THEN the system SHALL CONTINUE TO render the desktop navigation with Home, Events, FAQ, Gallery, and Our Teams exactly as it does now.
3.2 WHEN a mobile menu link (Events, FAQ, Gallery, Our Teams) is clicked THEN the system SHALL CONTINUE TO navigate/scroll to the corresponding section and close the menu.
3.3 WHEN the mobile menu is rendered THEN the system SHALL CONTINUE TO use the existing container styling (`md:hidden px-4 pb-4 space-y-2 bg-white shadow text-[#333333] text-base`) and existing link styling, spacing, and responsive layout.
3.4 WHEN the desktop Home link is clicked while on the homepage THEN the system SHALL CONTINUE TO prevent default and smooth-scroll to top, and when not on the homepage, navigate to "/".
3.5 WHEN the hamburger toggle button is clicked THEN the system SHALL CONTINUE TO open and close the mobile menu.
