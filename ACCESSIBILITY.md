# Accessibility

> This project is archived and no longer maintained, so the issues below won't be fixed here.

The web UI (`autorepro/static/`) was built to be usable with a keyboard and a screen reader, but it has **not been formally audited** against WCAG.

## What it does

- A "skip to content" link as the first focusable element.
- A visible focus outline (`:focus-visible`) on every interactive control.
- Labelled controls and `aria-label`s on pipeline stages, icons and status badges, so state isn't conveyed by colour alone.
- Pipeline status and notifications are in `aria-live` regions, so screen readers announce progress.
- Light and dark themes that follow the system setting, with a manual toggle.
- Layout that works at phone widths.

## Known gaps

- Screenshot alt text comes from the file name (for example "Step 3 submit"); it can't describe what the page actually showed.
- Colour contrast has only been checked by eye.

If you fork the project and fix any of these, a short note in your fork's README helps the next person.
