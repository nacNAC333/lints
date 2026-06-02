# Too Deep Object

**Lint ID:** `too-deep-object`

**Rule:** Objects should not be nested more than 12 levels deep.

## What

EO objects should be kept shallow. When nesting exceeds 12 levels, it's a sign that the code structure could benefit from refactoring.

## Why

Deep nesting makes code difficult to:
- Read and understand
- Debug
- Maintain
- Test

Use `[] > app` syntax or inline definitions to keep objects shallow.

## Examples

```eo
# Bad: deeply nested
[] > outer
  [] > inner1
    [] > inner2
      ...
        [] > inner12  ✗ too deep
```

```eo
# Good: use [] syntax or flatten
[] > outer > inner1 > inner2 > ... > inner12  ✓
```

## Fix

Refactor deeply nested objects using:
1. `[] > app` syntax for simple wrappers
2. Inline object definitions with `[] > name > ...`
3. Extract deeply nested objects into separate files