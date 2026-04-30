# Brief

- Source: exported marketing HTML bundle
- Fidelity target: exact desktop clone first, then system extraction
- Final purpose: preserve source and speed up future similar page builds
- Priority breakpoints: desktop and mobile

# Source Status

- HTML: available
- CSS: available
- JS: available but mostly decorative
- Fonts: local bundle available
- Images or icons: available

# Raw Asset Archive

- Preserved source: yes, frozen as the untouched reference bundle
- Storage location or strategy: keep a read-only raw directory and do all edits in copied working folders
- Gaps: none confirmed yet

# Replica Status

- Current fidelity: desktop close to source, mobile still needs spacing verification
- Desktop status: ready for token extraction
- Responsive status: one stacked card group still needs checking
- Interaction status: hover states preserved, motion not yet validated

# Page Structure Map

- Primary sections: hero, social proof band, feature grid, comparison section, CTA footer
- Repeated section patterns: icon-and-copy cards, quote blocks, button pairs
- Layout shell: centered content column with wide feature bands

# Token Inventory

- Colors: 1 primary accent, 2 neutral surfaces, 1 outline tone, 1 success accent
- Typography: display, section title, body, micro label
- Spacing: repeated 8/16/24/40 rhythm
- Radius and borders: two card radii, one input radius, one border color family
- Shadow and elevation: one light card shadow, one strong CTA shadow
- Motion: hover lift and fade transitions

# Component Inventory

- Canonical components: primary button, secondary button, stat card, quote card, feature card, top nav item
- States and variants: button hover, inverse button, compact card, emphasized card
- Components that still need normalization: footer nav cluster and comparison rows

# Reuse Opportunities

- Similar patterns worth merging: the three feature-card groups can become one canonical component family
- Page parts already reusable: CTA band and testimonial block
- System gaps: missing semantic naming for surface colors and button emphasis levels

# Working Copy Strategy

1. Keep the exported source frozen in a raw asset directory.
2. Create a reconstruction working copy that stays source-faithful.
3. Create a second system copy where tokens and canonical components are normalized.

# Open Gaps

- Mobile interaction states still need validation against the source behavior.
