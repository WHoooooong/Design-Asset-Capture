# Design Asset Research

This note captures the professional patterns behind `design-asset-capture`.

## Source-backed findings

### 1. Reusable UI needs one clear source of truth

Storybook positions itself as a single source of truth for UI, bringing together components, examples, and documentation in one place.
It also emphasizes that stories show how UI actually works, not just how it is supposed to look in a static mock.

Practical implication:
- a page replica is only the beginning
- reusable design assets need documented components, examples, and actual behavior references

### 2. Components should be modeled as predictable families, not isolated one-offs

Figma's component guidance says variants are predictable versions of a component that belong inside a structured component set.
Figma Dev Mode also surfaces component properties, code, assets, spacing, and token values for implementation work.

Practical implication:
- inventory components as families with variants and states
- extract predictable differences such as size, emphasis, status, or breakpoint behavior

### 3. Tokenization is what turns styling into a system

Fluent defines design tokens as stored values for styles like color, typography, spacing, and elevation, and separates global tokens from semantic alias tokens.
The Design Tokens Community Group specification formalizes groups as logical collections with hierarchical structure.

Practical implication:
- token extraction should not stop at raw colors
- group tokens into meaningful layers such as raw values, semantic roles, and component-level usage

### 4. Read-only inspection is valuable precisely because it protects the source

Figma Dev Mode is designed as a read-only surface for developers to inspect and translate designs into code without changing the design file.

Practical implication:
- preserving an untouched original asset before working abstractions is the right operational stance
- teams should distinguish source capture from later cleanup or refactor layers

## Derived working model

The sources above do not explicitly prescribe a "raw HTML freeze, then working copy" process.
That process is an operational inference built from:
- Storybook's source-of-truth principle
- Figma's read-only inspection model
- component-family thinking
- token hierarchy practice

Recommended layer model:
1. raw source asset
2. faithful reconstruction
3. normalized working copy
4. component and token system

## What to extract by default

### Tokens

- raw colors
- semantic colors
- typography roles
- spacing scale
- radii
- border treatments
- shadows
- breakpoints
- transitions

### Components

- navigation items
- buttons
- cards
- forms
- tags
- tables
- dialogs
- lists
- feedback states

### Documentation artifacts

- structure map
- component catalog
- variant map
- token map
- reuse notes

## Sources

- Storybook  
  https://storybook.js.org/
- Figma component variants fundamentals  
  https://help.figma.com/hc/en-us/articles/39636737843735-Components-collection-Variants-and-component-set-fundamentals
- Figma Dev Mode  
  https://www.figma.com/dev-mode/
- Figma developer docs: Working in Dev Mode  
  https://developers.figma.com/docs/plugins/working-in-dev-mode/
- Fluent 2 design tokens  
  https://fluent2.microsoft.design/design-tokens
- Design Tokens Community Group specification  
  https://www.w3.org/community/reports/design-tokens/CG-FINAL-format-20251028/
