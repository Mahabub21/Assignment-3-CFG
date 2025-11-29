# Language 1: L₁ = {aⁿbⁿ | n ≥ 1}

## Language Definition
**L₁** = {aⁿbⁿ | n ≥ 1}

This language consists of strings where the number of consecutive a's at the beginning equals the number of consecutive b's at the end, with at least one of each.

## Context-Free Grammar

**Non-terminals:** {S}  
**Terminals:** {a, b}  
**Start Symbol:** S  
**Productions:**
```
S → aSb
S → ab
```

## Grammar Explanation
- The recursive production `S → aSb` ensures equal numbers of a's and b's
- The base case `S → ab` provides the minimum string with n = 1
- This is an unambiguous CFG

## Sample Strings
1. `ab` (n = 1)
2. `aabb` (n = 2) 
3. `aaabbb` (n = 3)

## Derivation Examples

### String: `aabb`
```
S → aSb → a(aSb)b → a(ab)b → aabb
```

### String: `aaabbb`
```
S → aSb → a(aSb)b → aa(aSb)bb → aaa(ab)bbb → aaabbb
```

## Language Properties
- **Type:** Context-Free Language (Type 2)
- **Closure Properties:** Closed under union, concatenation, Kleene star
- **Recognition:** Can be recognized by pushdown automaton
- **Ambiguity:** Unambiguous grammar