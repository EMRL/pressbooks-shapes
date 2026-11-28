# Pressbooks Shapes

Pressbooks Shapes is a browser-based tool for arranging vector compositions with Pressbooks colours.

## Run locally

Open the index.html file in a modern browser.
The app does not require a build step or package installation.

## Concentric composition

Set the number of rings and colour groups, then tune the spacing and inner clearance. The editor keeps the preview bounded beside the core controls,
with group and section editing across the full width below. Less frequently used
adjustments are under Advanced settings. Band width is calculated from the ring
count, spacing, and inner clearance. The centre dot can be hidden, resized,
recoloured, and moved independently.

Variation is deterministic and starts at 0%, so the initial composition keeps
evenly aligned groups. Increase it to introduce increasingly visible per-ring
rotation. Whole-composition rotation turns the complete design inside the artboard;
each group can also be moved horizontally or vertically and rotated independently.
Choose group colours from a swatch-only Pressbooks palette. Each product family includes its documented 20, 40, 60, 80, 100, and 120 values. Groups start with their 100 colours, and the centre dot uses Commons Light 100. Adjust scale to explore other arrangements.

Use the individual sections grid to select a ring-and-group cell. Change its
colour, leave it empty, or restore the shared group colour. You can also empty
every section in a group at once. Enable **Make overlaps transparent** to make
areas shared by different groups transparent. Clicking a visible section in the
preview selects the same cell in the grid. Numeric fields sit
beside every slider for precise values. The artwork starts at 100% scale so it fits inside the artboard.

Select **Download SVG** to save a 600 by 600 vector file.
The background stays transparent unless you turn on the background control.

Colour controls open a swatch-only popover and offer documented Pressbooks palette values. The design type selector lists available and planned composition types.

## Export filenames

SVG downloads and exported JSON presets share a composition fingerprint, such as
`pressbooks-orbital-circles-d9d270e.svg` and
`pressbooks-orbital-circles-d9d270e.json`. The seven-character SHA-256 prefix
is derived from normalized preset settings, including the seed and Show all
state. Repeated exports of the same settings produce the same filename;
changes to the composition produce a different fingerprint in typical use.
The short fingerprint is not a guaranteed unique identifier.
