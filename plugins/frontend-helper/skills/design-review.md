Review UI components for accessibility, responsiveness, and design quality.

## What to check

### Accessibility
- Missing `alt` text on images
- Buttons without accessible labels
- Form inputs without associated labels
- Color contrast issues (WCAG AA minimum)
- Keyboard navigation support

### Responsiveness
- Fixed pixel widths that break on mobile
- Missing viewport meta tag
- Images without `max-width: 100%`
- Touch target sizes (minimum 44x44px)

### Design quality
- Inconsistent spacing (use design tokens/variables)
- Mismatched font sizes or weights
- Overly complex layouts that hurt readability

## Steps

1. Read the component files provided or recently changed
2. Check each category above
3. Report findings with severity and specific element references

## Output format

```
## Design Review

### Accessibility Issues
- [component:line] Issue + fix

### Responsiveness Issues
- [component:line] Issue + fix

### Design Quality
- Suggestions for visual consistency
```
