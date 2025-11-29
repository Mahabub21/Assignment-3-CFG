# Language 5: L₅ = {aⁱbʲcᵏ | i = j or j = k, i,j,k ≥ 1}

## Language Definition
**L₅** = {aⁱbʲcᵏ | i = j or j = k, i,j,k ≥ 1}

This language consists of strings where either the number of a's equals the number of b's, OR the number of b's equals the number of c's (or both conditions are met).

## Context-Free Grammar

**Non-terminals:** {S, P, Q}  
**Terminals:** {a, b, c}  
**Start Symbol:** S  
**Productions:**
```
S → P | Q
P → aPbc | aPc | abc
Q → aQc | abQc | abc
```

Wait, let me design this more carefully:

**Productions:**
```
S → P | Q  
P → XC
Q → AY
X → aXb | ab
Y → bYc | bc  
C → cC | c
A → aA | a
```

## Grammar Explanation
- `S → P | Q` creates union of two sublanguages
- `P` generates strings where i = j (equal a's and b's)
  - Uses X to generate equal a's and b's, C for any number of c's
- `Q` generates strings where j = k (equal b's and c's)  
  - Uses A for any number of a's, Y for equal b's and c's

## Sample Strings
1. `abc` (i=j=k=1, satisfies both conditions)
2. `aabbcc` (i=j=2, k=2, satisfies both conditions)
3. `aabc` (i=2, j=k=1, satisfies j=k condition)
4. `abcc` (i=1, j=k=2, satisfies j=k condition)  
5. `aabbc` (i=j=2, k=1, satisfies i=j condition)

## Derivation Examples

### String: `aabbcc` (via P path)
```
S → P → XC → (aXb)C → a(ab)bC → aabb(cC) → aabb(cc) → aabbcc
```

### String: `aabc` (via Q path)  
```
S → Q → AY → (aA)Y → aa(bc) → aabc
```

## Language Properties
- **Type:** Context-Free Language (Type 2)
- **Structure:** Union of two context-free languages
- **Complexity:** Requires careful design to avoid ambiguity