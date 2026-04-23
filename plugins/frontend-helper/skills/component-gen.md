Generate a React or Vue component with proper structure, TypeScript types, and styling.

## Steps

1. Ask the user (if not specified):
   - Framework: React or Vue?
   - Component name and purpose
   - Props needed
   - Any specific styling approach (Tailwind, CSS modules, styled-components)?

2. Generate the component with:
   - Proper TypeScript interface for props
   - Clean, readable JSX/template
   - Accessible HTML (aria labels, semantic elements)
   - Responsive layout considerations

3. Output the file(s) ready to copy-paste or write directly

## React example structure

```tsx
interface Props {
  title: string
  onClick: () => void
}

export function MyComponent({ title, onClick }: Props) {
  return (
    <button onClick={onClick} aria-label={title}>
      {title}
    </button>
  )
}
```

## Rules

- No default exports — use named exports
- Props interface before component definition
- Keep components focused: one responsibility per component
- Never add placeholder TODO comments in generated code
