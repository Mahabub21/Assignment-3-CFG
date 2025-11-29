# Language 4: L₄ = {aⁱbʲ | i ≠ j, i,j ≥ 1}

## Language Definition
**L₄** = {aⁱbʲ | i ≠ j, i,j ≥ 1}

This language consists of strings with unequal numbers of a's and b's, where both counts are at least 1.

## Context-Free Grammar

**Non-terminals:** {S, M, N}  
**Terminals:** {a, b}  
**Start Symbol:** S  
**Productions:**
```
S → M | N
M → aMb | aM | aa
N → aNb | bN | bb
```

## Grammar Explanation
- `S → M | N` creates union of two sublanguages
- `M` generates strings with more a's than b's
  - `M → aMb` matches some a's and b's
  - `M → aM` adds extra a's
  - `M → aa` base case with 2 a's, 0 b's
- `N` generates strings with more b's than a's  
  - `N → aNb` matches some a's and b's
  - `N → bN` adds extra b's
  - `N → bb` base case with 0 a's, 2 b's

## Sample Strings
1. `ab` ❌ (i = j = 1, not valid)
2. `aab` (i = 2, j = 1)
3. `abb` (i = 1, j = 2)  
4. `aaab` (i = 3, j = 1)
5. `abbb` (i = 1, j = 3)

## Language Properties
- **Type:** Context-Free Language (Type 2)
- **Structure:** Union of two sublanguages (more a's than b's, or more b's than a's)
- **Complexity:** More complex than simple counting languages