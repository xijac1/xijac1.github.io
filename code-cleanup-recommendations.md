# Code Cleanup Recommendations

Generated: Sat Oct 03 2026

## Summary

This static portfolio site is well-structured but has a few cleanup opportunities to improve maintainability, reduce redundancy, and follow best practices. Below is a prioritized list of actionable improvements.

## Key Findings

Overall the site works well with a SPA-like navigation pattern (dynamic content loading). Most pages are already converted to partials (content-only without full HTML wrappers), and there's minimal inline styling. The main issues are CSS duplication, small code quality improvements in JS, and organization.

---

## 1. CSS Cleanup (High Priority)

### 1.1 Consolidate duplicate `.mainunit` definitions
- **Location**: `assets/css/styles.css`
- **Issue**: Multiple overlapping definitions for `.mainunit`, `.project-card`, `.course-card`, `.certificate-card` throughout the file
- **Recommendation**: Group all card variant styles into a single organized section (base + variants) rather than scattering them
- **Impact**: Easier maintenance, reduced file size, fewer specificity conflicts

### 1.2 Consolidate `.quote-unit` styles
- **Location**: `assets/css/styles.css` (lines ~359-410, ~1590+ in dark theme)
- **Issue**: Quote unit styles are defined multiple times with overlapping rules
- **Recommendation**: Keep base styles in one place and dark theme overrides together
- **Impact**: Better organization

### 1.3 Remove redundant/repeated blocks
- **Location**: Around "Portfolio variant styles" comment (line ~1325)
- **Issue**: There's a dedicated section for portfolio variants that may partially duplicate earlier rules
- **Recommendation**: Merge into component section, delete duplicates
- **Impact**: ~100-200 lines reduction possible

### 1.4 Extract repeated values to CSS variables
- **Recommendation**: Use CSS custom properties for:
  - Colors (backgrounds, borders, text)
  - Spacing (padding, gaps, margins)  
  - Border radius, shadows
  - Font families
- **Example**: Define `--bg-card`, `--border-color`, `--shadow-sm` etc.
- **Impact**: Easier theming, consistency

---

## 2. JavaScript Cleanup (Medium Priority)

### 2.1 Extract page-specific initializers
- **Location**: `assets/js/main.js`
- **Issue**: Page init logic is mixed in `loadPage()` function (lines ~200-250)
- **Recommendation**: Create a router/initializer map for better organization:
```js
const pageInitializers = {
  'pages/quotes.html': async () => { ... },
  'pages/projects.html': async () => { ... },
  'pages/home.html': async () => { ... },
  'pages/contact.html': async () => { ... },
  'pages/resume.html': async () => { ... }
};
```
- **Impact**: Cleaner, more testable, easier to extend

### 2.2 Add error handling for fetches
- **Location**: `loadPage()` function
- **Issue**: If page fetch fails, it throws but error isn't shown to user (just logged)
- **Recommendation**: Show user-friendly error state in `#dynamic-content`
- **Impact**: Better UX

### 2.3 Consolidate event listeners
- **Observation**: Multiple document-level click listeners (theme toggle, home btn) - works fine but could be organized
- **Recommendation**: Consider event delegation pattern more consistently
- **Impact**: Minor, current approach is fine

### 2.4 Remove unused code/comments
- **Check**: Look for commented code blocks or unused variables
- **Recommendation**: Clean up any development leftovers
- **Impact**: Cleaner codebase

---

## 3. HTML/Structure Cleanup (Low Priority)

### 3.1 Remove unused inline styles
- **Location**: `pages/home.html` (lines ~17-18)
- **Current**: Two inline styles on scroll indicator elements
- **Recommendation**: Move to CSS classes in `styles.css`:
```css
.scroll-bounce { color: var(--text-muted, #888); }
#scrollText { font-size: 0.62rem; letter-spacing: 0.12em; text-transform: uppercase; font-weight: 500; }
```
- **Impact**: Better separation of concerns

### 3.2 Consistent class naming
- **Observation**: Mix of naming styles (`mainunit`, `onepointone`, `twopointtwo`, kebab-case)
- **Recommendation**: Consider migrating to more semantic BEM-style or consistent kebab-case over time
- **Impact**: Long-term maintainability (non-urgent)

### 3.3 Optimize external resource loading
- **Location**: `index.html`
- **Current**: Loads many external scripts/styles (Bootstrap, AOS, Supabase, Turnstile, Feather)
- **Recommendation**: Consider adding `defer` where appropriate (already have `async defer` for Turnstile) and potentially self-hosting for production
- **Impact**: Performance improvement optional

---

## 4. File Organization (Nice-to-have)

### 4.1 Consider splitting CSS
- **Suggestion**: Split `styles.css` into logical modules:
  - `base.css` - Reset, typography, variables
  - `layout.css` - Sidebar, main content, grid
  - `components.css` - Cards, buttons, forms, dropdowns
  - `pages.css` - Page-specific styles
  - `themes.css` - Dark theme overrides

**Note**: Current single file is fine for this size (~1660 lines). Splitting adds HTTP requests unless bundled.

### 4.2 Document code patterns
- **Recommendation**: Add brief comments for complex logic (theme switching, SPA routing)
- **Impact**: Better onboarding for future changes

---

## Quick Wins (Do First)

1. **Move inline styles from home.html** - 2 lines, trivial fix
2. **Extract page initializers in main.js** - Improves organization without breaking functionality  
3. **Consolidate duplicate CSS blocks** - Biggest maintainability gain
4. **Add CSS variables for theme colors** - Makes dark/light theme easier to maintain

---

## Priority Summary

| Item | Priority | Effort | Impact |
|---|---|---|---|
| CSS deduplication | High | Medium | High |
| CSS variables | High | Medium | High |
| Page initializers | Medium | Low | Medium |
| Error handling | Medium | Low | Medium |
| Inline style extraction | Low | Trivial | Low |
