# src/hooks/

11 custom React hooks — strict types, no barrel exports.

## CRITICAL: PascalCase Filenames

- **Correct**: `UseTheme.ts`, `UseProjects.ts`, `UseScrollAnimation.ts`
- **Wrong**: `useTheme.ts`, `useProjects.ts`
- New hooks: `UseMyHook.ts` — PascalCase, always

## Hook Registry

| Hook | Description |
| --- | --- |
| `UseAnalytics.ts` | Route pageview state/readiness (`usePageviewTracking`); interaction events call the typed analytics adapter directly |
| `UseBlogPosts.ts` | Snapshot-backed blog post listing/lookup |
| `UsePageTitle.ts` | Dynamic document title; returns `void` |
| `UseParallax.ts` | Scroll-based parallax transforms |
| `UseProgressiveImage.ts` | IntersectionObserver-gated image loading; returns the image ref and load/error/visibility state |
| `UseProjectFilter.ts` | Client-side filtering/sorting for project grids |
| `UseProjects.ts` | Snapshot-backed projects hook — synchronous, no loading/error states |
| `UseScrollAnimation.ts` | Intersection Observer triggers, respects `prefers-reduced-motion` |
| `UseSyntaxHighlighting.ts` | Syncs the app theme with the highlighting utility; GitHub Pages builds render escaped plain code without initializing Shiki |
| `UseTheme.ts` | **Primary hook** — wraps `ThemeContext`, 20-property `UseThemeReturn` interface |
| `UseThemeContext.ts` | Raw `ThemeContext` accessor used by `UseTheme.ts`; feature consumers use `useTheme()` |

## Patterns

- **Compound returns**: Hooks exposing multiple values use return objects; side-effect-only hooks such as `usePageTitle` return `void`
- **Explicit return types**: Reuse existing domain types where appropriate (`useThemeContext` returns `ThemeContextValue`); define in-file interfaces for compound returns
- **Theme access**: Components and feature hooks use `useTheme()`; `UseTheme.ts` uses `useThemeContext()` to implement that public hook
- **Projects/blog data**: Both are build-time snapshot reads (`projects-snapshot.json`, `blog-snapshot.json`) — no runtime API calls, no loading state
- **Analytics**: Keep route pageview state/readiness in `UseAnalytics.ts`; interaction events use the typed adapter in `src/utils/analytics.ts`, not interaction-tracking hooks

## Testing

- **Location**: `tests/hooks/` (9 of 11 hooks currently have matching test files)
- **Framework**: Vitest + React Testing Library
- **No dedicated test files**: `UseSyntaxHighlighting`, `UseThemeContext`; `UseThemeContext` is exercised indirectly by theme consumers, so a missing matching filename does not imply zero coverage
