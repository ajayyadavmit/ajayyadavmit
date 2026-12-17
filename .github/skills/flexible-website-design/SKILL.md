---
name: flexible-website-design
description: "Use when designing, building, structuring, or deploying a flexible website. Covers HTML, CSS variables, project architecture, README documentation, GitHub Pages, GitHub Actions, and Firebase Hosting."
argument-hint: "Describe the website, audience, required behavior, and any preferred technology or hosting."
---

# Flexible Website Design

Build maintainable websites with a clear visual direction, a proportionate project architecture, documented design tokens, and a deployment choice that fits the site's needs.

## Procedure

1. Inspect the repository before choosing tools. Identify its framework, build scripts, existing components, design conventions, and deployment setup. Preserve working conventions and avoid introducing a new framework without a concrete need.
2. Clarify or infer the site's audience, content, pages, interactions, and responsive requirements. If a key choice would materially change the architecture, ask before committing to it.
3. Choose the simplest architecture that supports the requirements. For a small site without an existing stack, prefer semantic HTML, CSS, and JavaScript with separate files for page structure, styles, behavior, and assets. Keep files and components focused on one responsibility.
4. Reuse shared page elements such as headers and footers through the project's framework or build tooling when available. Plain HTML does not natively import partial files; do not create `header.html` or `footer.html` that will not actually be included. For a simple no-build site, keep the implementation straightforward or add a lightweight build step only when reuse justifies it.
5. Define adaptable design tokens as CSS custom properties in a clearly named stylesheet, usually under `:root`. Prefer tokens for colors, typography, spacing, content widths, borders, and other values that should be easy to adjust. Use the existing design system when the project has one.
6. Document the architecture and customization points in the root `README.md`. Include the purpose of important folders and files, how to run or build the site, how deployment works, and a table of CSS variables with each variable's default value, purpose, and effect when changed. Keep this documentation synchronized with the implementation.
7. Choose hosting based on actual requirements and briefly explain the choice:
   - Use GitHub Pages for a static site that can be served as files or as a static build.
   - Use GitHub Actions when automated checks, builds, or deployment are useful. Actions is the automation mechanism, not the hosting service; it can deploy to GitHub Pages or another host.
   - Use Firebase Hosting when its hosting features, preview channels, rewrites, or integration with Firebase services are needed. A static frontend can also use Firebase services without requiring Firebase Hosting.
   - Choose one hosting target unless the user needs multiple environments. Keep deployment credentials and secrets out of source files.
8. Verify the result using the project's available checks. At minimum, check the production build or serving path, responsive behavior at mobile and desktop widths, navigation and links, and that referenced assets load. Update the README with the exact relevant commands and report any checks that could not be run.

## Quality Criteria

- The visual design is tailored to the site's subject and audience, not a generic template.
- The file structure is understandable and no more complex than the site's needs.
- Shared elements are genuinely reused rather than represented by unconnected placeholder files.
- Design tokens are centralized and their purpose and tuning effects are documented in the README.
- Hosting and automation choices are justified by the site's requirements, not added by default.