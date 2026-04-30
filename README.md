# design-asset-capture

Turn existing HTML pages into preserved original assets, reusable design tokens, and a component inventory that supports future recreation work.

## What it does

- starts by restoring or capturing the source page as faithfully as possible
- preserves an immutable original asset before any redesign or cleanup begins
- creates a working copy for later modifications
- inventories page structure, design tokens, and reusable components
- helps teams rebuild similar pages faster from a clearer system foundation

## Why it matters

Teams often jump straight into editing copied HTML and lose the most accurate reference version of the page.
This skill forces a better sequence:
capture first, preserve the original, reconstruct faithfully, then abstract tokens and components from a clean working copy.

## When to use it

- recreating a web page from HTML, CSS, and assets
- preparing a design-system inventory from a live or archived page
- preserving source material before cleanup or redesign
- extracting reusable UI patterns from an existing product

## What to provide

- source HTML or a URL
- related CSS, JS, fonts, and images if available
- target fidelity: exact clone, close reconstruction, or system extraction
- priority breakpoints or devices
- whether the page is static or includes key interactions worth preserving

## What you get

- a raw asset preservation strategy
- a replica status view
- a page structure map
- a token inventory for color, type, spacing, radius, and shadow
- a reusable component inventory with states and variants
- a working-copy strategy for future edits
- guidance for rebuilding similar pages faster

## Flow

```mermaid
flowchart TD
    A[Collect source HTML and assets] --> B[Preserve immutable raw copy]
    B --> C[Reconstruct original page faithfully]
    C --> D[Duplicate into working copy]
    D --> E[Extract tokens and components]
    E --> F[Package structure inventory and rebuild guidance]
```
