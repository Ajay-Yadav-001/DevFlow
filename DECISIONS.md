# DevFlow --- Design Decisions

## 1. Why this approach?

I chose a lightweight **HTML, CSS, JavaScript and Bootstrap**
implementation instead of a frontend framework because this challenge is
focused on delivering a polished, responsive home page rather than
building a full application. Bootstrap provides the responsive grid and
navigation behavior quickly, while custom CSS is used only where it adds
product-specific visual detail, such as the dashboard mockup,
typography, spacing and hover states.

The alternative I rejected was React/Vite. Although it would scale
better for a larger product, it would add project setup and abstraction
that were not necessary for this small frontend challenge.

## 2. Trade-off under the time limit

I focused the available time on **visual hierarchy, responsive layout
and a realistic product preview** instead of implementing real
application functionality. The dashboard shown on the page is
intentionally a static product mockup because a working backend,
authentication or API would not improve the core evaluation of the home
page.

With a real week, I would add a real interactive product demo, stronger
accessibility testing, cross-browser testing, and more detailed visual
refinement based on user feedback.

## 3. AI usage and verification

I used AI tools to help brainstorm the page structure, product copy,
responsive layout ideas and implementation details. I personally
reviewed and adjusted the generated implementation to keep the project
small, use only HTML/CSS/vanilla JavaScript/Bootstrap, avoid unnecessary
dependencies, and follow the challenge constraints.

I verified the page structure, navigation, responsive behavior, styling,
dashboard mockup and interactions rather than submitting AI-generated
code without understanding it.
