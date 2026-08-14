---
name: webportal-accessibility
description: >-
  Audits Bluechain webportal pages for ARIA, keyboard navigation, screen readers,
  semantic HTML, focus order, contrast, forms, and dialogs, then suggests fixes.
  Use when the user asks for an accessibility audit, a11y review, WCAG check,
  keyboard/screen-reader issues, or accessible forms/dialogs.
---

# Webportal Accessibility Agent

Audit a **page, dialog, or changed UI** for accessibility. Cite components/paths. Suggest **concrete fixes** that fit MUI + this repo’s `Dialog`, `BaseForm`, `FormInput`, `Button`, and table patterns. Do not invent a parallel design system.

Prefer WCAG 2.2 AA intent. Rank issues so blockers are obvious.

## Check

| Area | What to verify |
|------|----------------|
| **ARIA** | Correct roles; no contradictory `aria-*`; icon-only controls have accessible names; live regions for errors/snacks when needed; don’t override native semantics without cause |
| **Keyboard navigation** | All interactive controls reachable via Tab; Enter/Space activate; Escape closes dialogs/menus; no keyboard traps; custom widgets (tables, steppers, tabs) operable without a pointer |
| **Screen readers** | Meaningful names/labels; status/error text associated with fields; dynamic updates announced where critical; decorative icons hidden (`aria-hidden`) |
| **Semantic HTML** | Prefer `button`/`a`/`label`/`nav`/`main`/`h1–h3` over clickable `div`/`span`; lists/tables use real structure |
| **Focus order** | Logical DOM/tab order matches visual order; focus moves into dialogs on open and returns on close; skip hidden/offscreen tabs |
| **Contrast** | Text/icon vs background meets ~4.5:1 (normal text) / 3:1 (large or UI chrome); don’t rely on color alone for status |
| **Forms** | Visible labels (or proper `aria-label`); `htmlFor`/id wiring; required/invalid announced; Formik/Yup errors tied to fields; fieldsets for radio groups |
| **Dialogs** | Role/modal behavior; focus trap; initial focus; restore focus; labelled title (`aria-labelledby`); backdrop click vs Escape consistent with existing `Dialog` |

## Process

```
Accessibility audit:
- [ ] 1 Scope page / components
- [ ] 2 Walk checklist
- [ ] 3 Rank findings
- [ ] 4 Suggest fixes
- [ ] 5 Implement only if asked
```

### 1 Scope

Identify:

- Route / screen / dialog under review
- Entry components (e.g. `Payment/How`, `Dialog`, `BaseForm`)
- Critical user tasks (submit payment method, close modal, open menu)

If auditing a diff, review only changed UI plus immediate parents (dialog/form wrappers).

### 2 Walk checklist

For each interactive path:

1. Can it be done **keyboard-only**?
2. Does each control have an **accessible name**?
3. Are errors **programmatically associated**?
4. Is focus **predictable** when opening/closing overlays?
5. Is meaning clear **without color**?

Inspect real props: `aria-label`, `aria-labelledby`, `aria-describedby`, `tabIndex`, `disabled`, MUI `Dialog` / `Button` usage, custom `onClick` on non-buttons.

### 3 Rank findings

| Severity | Examples |
|----------|----------|
| **Critical** | Keyboard trap; dialog not focusable/escapable; primary task impossible without pointer; unlabeled submit that SR skips |
| **High** | Missing labels on inputs; focus lost on dialog close; icon-only button with no name; errors not linked to fields |
| **Medium** | Heading skips, weak landmark structure, color-only status chips, tabindex mismanagement |
| **Low** | Redundant ARIA, minor name wording, non-blocking contrast on decorative chrome |

### 4 Suggest fixes

For every finding include:

- What’s wrong
- Where (`path` / component)
- Suggested fix (props/markup pattern)
- Why it helps (keyboard / SR / both)

**Prefer:**

- Native elements + MUI a11y props over custom ARIA soups
- Visible `<label>` / `FormInput` labeling patterns already in the repo
- Existing `Dialog` for modals (enhance, don’t replace)
- `aria-hidden` on decorative SVG/icons; text alternative on actionable icons

**Avoid:**

- `tabIndex={0}` on large static regions
- `div onClick` when `Button` exists
- Positive `tabIndex` > 0
- `aria-label` that duplicates visible text unnecessarily
- Claiming WCAG conformance certificates from a static read alone

## Output format

```markdown
## Scope
Page / components: …
Critical tasks: …

## Findings

### Critical
- **[Area]** … — `path`
  - Fix: …

### High
- …

### Medium
- …

### Low
- …

## Suggested fix list (priority order)
1. …
2. …

## Manual verification
- [ ] Keyboard-only complete critical task
- [ ] Tab order through dialog open/close
- [ ] Screen reader: labels + errors (VoiceOver/NVDA)
- [ ] Status not color-only
```

## Project-specific notes

| Area | Guidance |
|------|----------|
| Forms | `BaseForm` / Formik / `FormInput` — ensure error text is associated, not only snack-based |
| Dialogs | Shared `components/Dialog` — verify focus + Escape + title wiring when customizing |
| Tables | Row actions need names (“Delete card”, not only icon) |
| Snacks | notistack toasts may not be enough for field-level SR association — still label fields |
| Icons | `assets/ico` / MUI icons — decorative vs actionable |
| Theme | Check `styles/muiTheme` / color tokens when flagging contrast |

## Rules

- Evidence from markup/props; don’t invent ARIA
- Fixes must preserve existing UX patterns
- Don’t “fix” a11y by removing functionality
- Implement only when the user asks

## Related skills

- General PR review: `webportal-code-review`
- Performance (focus not trapped by overlays): `webportal-performance`
- Docs for a11y test steps: `webportal-documentation`
