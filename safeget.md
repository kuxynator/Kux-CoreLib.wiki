# `safeget` – Safe Retrieval of Nested Table Values

## What is `safeget`?

`safeget` is a utility function that allows safe access to nested table values in Lua. It prevents errors caused by accessing `nil` values in deeply nested structures and ensures that code does not break due to missing keys.

## Why Use `safeget`?

- **Prevents nil access errors**  
  Avoids runtime errors when trying to access non-existent keys in nested tables.
- **Cleaner and safer code**  
  Eliminates the need for multiple manual `if` checks.
- **Flexible key handling**  
  Works with deeply nested structures.

## Usage

### Without `safeget` (Manual Checking)

```lua
local value
if data and data.raw and data.raw.radar and data.raw.radar["example"] then
    value = data.raw.radar["example"]
end
```

### With `safeget`

```lua
local value = safeget(data.raw, "radar", "example")
```

If any of the intermediate tables are `nil`, `safeget` simply returns `nil` instead of causing an error.

## Automatic Path Splitting

`safeget` supports both **string-based paths** and **direct table references**.

### Using a Global Variable Path

If a **string path** is passed, `safeget` automatically splits it and treats the first element as a **global variable**:

```lua
local value = safeget("data.raw.radar.example")
```
The first element (data in this case) must be a global variable, or the lookup will fail.

## Using a Table with a Nested String Path
Alternatively, safeget can take an explicit table reference as the first argument, followed by a string-based path:
```
local value = safeget(data, "raw.radar.example")
```
This ensures that data itself does not have to be a global variable.

## Example: Using `safeget` with `set_1`

```lua
if set_1(safeget(data.raw, "radar", "example") and _1.next_update=="foo") then
    -- use _1
    _1.next_update = "bar"
end
```

This ensures that `_1` is only set if the value exists, making the code more robust.

## Best Practices

- Use `safeget` when accessing deeply nested tables where keys might be missing.
- Combine `safeget` with `set_1` or `set_n` for efficient value handling.
- Avoid excessive nesting of `safeget` calls; instead, use logical structuring.

## Conclusion

`safeget` simplifies safe table access in Lua by reducing the need for redundant `if` checks and preventing `nil` access errors. It enhances code clarity and robustness in nested data structures.
