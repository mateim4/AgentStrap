# UI/UX Acceptance Criteria Template

> This template is used by the bootstrapping agent to generate `.agentstrap/criteria/UI_UX_ACCEPTANCE_CRITERIA.md` in the target project when the user indicates they have a frontend that needs UI/UX acceptance criteria. It defines the quality bar for all frontend work.
>
> Based on the AI Workspace Setup Scripts template, expanded with WCAG 2.2 AA compliance and Core Web Vitals targets.

---

## Template

```markdown
# UI/UX Acceptance Criteria — {project_name}

> **Purpose:** Every frontend change must meet these criteria before it is considered complete. AI agents should verify these criteria when implementing or reviewing UI changes.
>
> **Standard:** WCAG 2.2 AA compliance, Core Web Vitals targets, cross-browser compatibility.
>
> **Last Updated:** {setup_date}

---

## 1. Visual Fidelity and Design System Integrity

### 1.1 Typography Standards
- [ ] Font rendering uses consistent antialiasing across platforms
- [ ] Text scales fluidly using `clamp()` or responsive units where appropriate
- [ ] Line-height is proportional (1.4-1.6 for body text, 1.1-1.3 for headings)
- [ ] Maximum line length capped at 60-80 characters for readability
- [ ] `font-display: swap` or `optional` prevents Flash of Invisible Text (FOIT)
- [ ] All required character sets are supported (check i18n requirements)
- [ ] No raw font sizes — all typography uses design system tokens/scale

### 1.2 Spacing System
- [ ] All spacing uses design tokens or system scale — no magic numbers
- [ ] Container padding adjusts appropriately across breakpoints
- [ ] Components have no external margins (parent layout handles spacing)
- [ ] Consistent spacing rhythm throughout the application

### 1.3 Color System
- [ ] All colors use CSS custom properties or design tokens — no hardcoded hex/rgb values
- [ ] Semantic color usage: body text uses text colors, semantic colors reserved for indicators
- [ ] Dark mode and light mode both validated for correct color application
- [ ] No color is the sole means of conveying information (WCAG 1.4.1)

### 1.4 Asset Management
- [ ] Icons are SVG (resolution independent) or from the project's icon library
- [ ] Images use modern formats (WebP/AVIF) with JPEG/PNG fallbacks where supported
- [ ] Responsive images use `<picture>` element or `srcset` for art direction
- [ ] All images have appropriate, descriptive `alt` attributes
- [ ] Decorative images use `alt=""` or are applied via CSS

---

## 2. Responsive Design

### 2.1 Breakpoint Strategy

| Token | Width Range | Requirements |
|-------|-------------|--------------|
| xs (Mobile Portrait) | 320px - 480px | Single column, collapsed navigation, 16px minimum font |
| sm (Mobile Landscape) | 481px - 768px | Fluid grids, modals fit viewport height |
| md (Tablet) | 769px - 1024px | Navigation expands, multi-column grids |
| lg (Desktop) | 1025px - 1440px | Full views, hover interactions enabled |
| xl (Ultra-Wide) | 1441px+ | Max-width container, centered content, no stretched layouts |

### 2.2 Responsive Checklist
- [ ] No unintentional horizontal scroll on any viewport width
- [ ] Touch targets minimum 44x44px on mobile (WCAG 2.5.8)
- [ ] Data tables have defined mobile behavior (horizontal scroll, card layout, or column hiding)
- [ ] Orientation changes (portrait to landscape) preserve user input and scroll position
- [ ] Modals and dialogs adapt to landscape orientation (full-screen or scrolling body)
- [ ] Navigation is usable on all breakpoints (hamburger menu, sidebar collapse, etc.)
- [ ] Form layouts reflow appropriately on narrow viewports

---

## 3. Component Interaction States

### 3.1 Required States (for every interactive element)
- [ ] **Default (Rest):** Standard appearance, clearly identifiable as interactive
- [ ] **Hover:** Visual feedback on mouse hover (not just color — consider scale, underline, shadow)
- [ ] **Focus:** High-contrast focus ring (3:1 minimum contrast), never obscured by other elements
- [ ] **Active (Pressed):** Tactile feedback (darker color, slight depression, or scale change)
- [ ] **Disabled:** Visually distinct (reduced opacity or muted), not focusable via keyboard, `aria-disabled="true"` if semantically disabled
- [ ] **Loading:** Prevents double-submission, shows spinner or state change, maintains layout dimensions

### 3.2 Loading Patterns
- [ ] Skeleton screens for initial page loads and large content areas
- [ ] Spinners for short, localized actions (under 2 seconds)
- [ ] Progress bars or step indicators for processes lasting 2-10 seconds
- [ ] Background process indicators for operations over 10 seconds (with cancel option)
- [ ] All loading animations respect `prefers-reduced-motion` media query

### 3.3 Empty States
- [ ] Visual indicator (illustration, icon, or styled placeholder)
- [ ] Explanatory copy (why it is empty — not just "No data")
- [ ] Call to action (clear path to populate — button, link, or instruction)
- [ ] Different empty states for "never had data" vs "filtered to nothing" vs "error loading"

### 3.4 Error States
- [ ] Inline errors adjacent to the triggering element
- [ ] Page-level error boundaries with recovery options (retry, go back, contact support)
- [ ] Network error handling with retry mechanism
- [ ] Graceful degradation when a component fails (does not break the page)

---

## 4. Forms and Validation

### 4.1 Validation Behavior
- [ ] Critical fields validate inline with debounce (300-500ms after typing stops)
- [ ] Success states shown for valid inputs in complex forms (green check, border change)
- [ ] On-submit validation moves focus to the first invalid field
- [ ] Error messages are adjacent to the field, not only at the top of the form
- [ ] Validation does not trigger while the user is actively typing (debounced)

### 4.2 Error Messaging
- [ ] Specific, actionable instructions — not "Invalid input" or "Error"
- [ ] Error containers have `role="alert"` or are linked via `aria-describedby`
- [ ] Visual error cues (red border, icon) accompanied by text description
- [ ] Error messages persist until the issue is resolved (not auto-dismissing)

### 4.3 Input Mechanics
- [ ] Correct HTML5 input types used (`email`, `tel`, `number`, `url`, `date`)
- [ ] Proper `autocomplete` attributes for personal data fields (name, email, address)
- [ ] Mobile keyboards triggered correctly (numeric keyboard for phone, email keyboard for email)
- [ ] Input masks or formatting hints provided for structured data (phone numbers, dates)
- [ ] Clear/reset functionality for search inputs and filters

### 4.4 Form UX
- [ ] Multi-step forms show progress indicator and allow backward navigation
- [ ] Form data preserved on back-navigation (not lost when returning to previous step)
- [ ] Destructive actions require confirmation (delete, discard changes)
- [ ] Unsaved changes warning when navigating away from dirty forms

---

## 5. Accessibility (WCAG 2.2 AA)

### 5.1 Semantic Structure
- [ ] Semantic HTML landmarks: `<header>`, `<nav>`, `<main>`, `<footer>`, `<aside>`
- [ ] Heading hierarchy without skipping levels (h1 -> h2 -> h3, not h1 -> h3)
- [ ] "Skip to Main Content" link as the first focusable element on every page
- [ ] Lists use `<ul>`, `<ol>`, `<dl>` — not styled `<div>` elements
- [ ] Tables use `<th>`, `scope`, and `<caption>` for data tables

### 5.2 Keyboard Operability
- [ ] All interactions work without a mouse (Tab, Enter, Space, Arrow keys, Escape)
- [ ] Modal focus trapping: focus enters modal -> trapped inside -> returns to trigger on close
- [ ] Focus indicators meet 3:1 contrast minimum against all backgrounds
- [ ] Custom dropdown/select components support full keyboard navigation (arrows, home, end, type-ahead)
- [ ] No keyboard traps (user can always Tab away, except intentional modal traps)
- [ ] Keyboard shortcuts documented and do not conflict with browser/OS shortcuts

### 5.3 Color and Contrast
- [ ] Normal text (under 18pt): 4.5:1 contrast ratio minimum
- [ ] Large text (18pt+ or 14pt bold+): 3:1 contrast ratio minimum
- [ ] UI components and graphical objects: 3:1 contrast against adjacent colors
- [ ] Focus indicators: 3:1 contrast against the surrounding area
- [ ] Dark mode contrast re-validated (not just inverted light mode)
- [ ] Color is not the sole means of conveying information (use icons, text, patterns)

### 5.4 ARIA and Screen Readers
- [ ] Dynamic content changes announced via `aria-live` regions
- [ ] Custom widgets use correct ARIA roles, states, and properties (WAI-ARIA Authoring Practices)
- [ ] Form inputs have visible labels AND associated `<label>` elements (or `aria-label`)
- [ ] Error messages linked to inputs via `aria-describedby`
- [ ] Loading states announced to screen readers
- [ ] Page title updates on route changes in SPAs

### 5.5 User Preferences
- [ ] `prefers-reduced-motion` disables all non-essential animations
- [ ] `prefers-color-scheme` respected for auto dark/light mode (if supported)
- [ ] High Contrast Mode support (Windows) — UI remains usable
- [ ] Content readable and functional at 200% browser zoom
- [ ] Text resizing up to 200% does not cause content overlap or loss

---

## 6. Performance (Core Web Vitals)

### 6.1 Targets

| Metric | Target | What It Measures |
|--------|--------|-----------------|
| LCP (Largest Contentful Paint) | ≤ 2.5s | Time to render the largest visible element |
| INP (Interaction to Next Paint) | ≤ 200ms | Responsiveness — time from interaction to visual feedback |
| CLS (Cumulative Layout Shift) | ≤ 0.1 | Visual stability — unexpected layout shifts |

### 6.2 Performance Checklist
- [ ] Images optimized (WebP/AVIF, properly sized, responsive srcset)
- [ ] Critical CSS inlined or preloaded, non-critical CSS deferred
- [ ] JavaScript code-split by route (lazy loading for non-critical routes)
- [ ] Off-screen images and iframes use `loading="lazy"`
- [ ] All images and media have explicit `width` and `height` or `aspect-ratio` (prevents CLS)
- [ ] Fonts preloaded with `<link rel="preload">` and display-swap
- [ ] No layout shifts caused by dynamically loaded content (reserve space with skeletons)
- [ ] Third-party scripts loaded asynchronously or deferred
- [ ] Bundle size monitored — no single route chunk over 200KB gzipped
- [ ] Network requests minimized — batch API calls, use caching

---

## 7. Browser Compatibility

### 7.1 Support Matrix

| Browser | Minimum Version | Priority |
|---------|----------------|----------|
| Chrome / Edge | Last 2 major versions | Primary |
| Firefox | Last 2 versions + latest ESR | Primary |
| Safari (macOS + iOS) | Last 2 major versions | Primary |
| Samsung Internet | Last 2 versions | Secondary |
| Mobile Chrome (Android) | Last 2 versions | Primary |
| Mobile Safari (iOS) | Last 2 versions | Primary |

### 7.2 Compatibility Checklist
- [ ] Core functionality works on all primary browsers
- [ ] Cosmetic/progressive features degrade gracefully on older browsers
- [ ] CSS features checked against Can I Use for browser support
- [ ] No browser-specific CSS hacks without documented fallbacks
- [ ] Touch and pointer events handled for hybrid devices (Surface, iPad)

---

## 8. File Integrity

### 8.1 Encoding Requirements
- [ ] UTF-8 encoding WITHOUT BOM for all source files
- [ ] No null bytes in source files
- [ ] Consistent line endings (LF preferred, configured in `.editorconfig` or `.gitattributes`)
- [ ] EditorConfig or Prettier configured for consistent formatting

### 8.2 Build Output
- [ ] Production build produces no warnings or errors
- [ ] No source maps shipped to production (unless intentionally for debugging)
- [ ] No development-only code in production bundles (console.log, debug flags)
- [ ] Asset filenames include content hashes for cache busting

---

## 9. Global Checklist

### Navigation and Structure
- [ ] Active page/section indicated in navigation (`aria-current="page"`)
- [ ] Sticky/fixed elements do not obscure content on small screens
- [ ] Breadcrumbs exist for hierarchies deeper than 2 levels
- [ ] Back button behavior is predictable (browser history correct in SPA)
- [ ] URL reflects application state (deep-linkable, shareable)

### Images and Media
- [ ] All images scale within their containers (`max-width: 100%`)
- [ ] No images cause horizontal scroll on any viewport
- [ ] Lazy loading for off-screen content, eager for above-the-fold
- [ ] Video/audio has controls and does not autoplay with sound

### Interaction Quality
- [ ] Logical tab order (Left to Right, Top to Bottom in LTR layouts)
- [ ] All button and link states verified (rest, hover, focus, active, disabled)
- [ ] Click/tap areas minimum 44x44px for touch targets
- [ ] Double-click/double-tap prevention on submission buttons
- [ ] Scroll behavior is smooth and predictable (no scroll jacking)

### Critical Accessibility (Final Verification)
- [ ] No keyboard traps (except intentional modal traps)
- [ ] Custom widgets use correct ARIA patterns (WAI-ARIA Authoring Practices)
- [ ] Layout fully functional at 200% zoom
- [ ] Information never conveyed by color alone
- [ ] Screen reader announces route changes, dynamic content, and errors

---

*This document defines the quality bar for all frontend work on {project_name}. Every UI change should be verified against these criteria before submission.*
```

---

## Usage Notes for the Bootstrapping Agent

1. Replace `{project_name}` and `{setup_date}` with actual values
2. If the project uses a specific design system (e.g., Fluent UI, Material, Tailwind), add a section referencing the component library
3. If the project is desktop-only (e.g., Tauri/Electron), adjust the responsive design section accordingly (fewer breakpoints, no mobile requirements)
4. If the project has specific performance budgets, update the Core Web Vitals targets
5. If the project targets specific browsers beyond the default matrix, update section 7
6. The browser support matrix dates are set for 2025+ — update if needed
