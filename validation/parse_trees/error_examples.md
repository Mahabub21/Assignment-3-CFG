# Parse Tree Examples for Incorrect CFGs

## ChatGPT Error - Language 5

**Language:** L₅ = {aⁱbʲcᵏ | i = j or j = k, i,j,k ≥ 1}
**Invalid String Generated:** `aabbc` (i=2, j=2, k=1)
**Problem:** Satisfies i=j but grammar structure limits c generation

**ChatGPT's Incorrect Grammar:**
```
S → P | Q
P → aPbc | P'
P' → aP'b | ab
Q → aQc | Q'  
Q' → bQ'c | bc
```

**Parse Tree for `aabbc`:**
```
         S
         |
         P
         |
      aPbc
    /  |  \
   a   P   bc
       |   
      P'   
      |
     aP'b
   / | \
  a  P' b
     |
     ab
```

**Derivation Steps:**
1. S → P
2. P → aPbc  
3. P → P' (substitution)
4. P' → aP'b
5. P' → ab

**Result:** a + a(ab)b + bc = aabbc

**Error Explanation:** The string `aabbc` has i=2, j=2, k=1. While it satisfies the condition i=j, it should be valid in L₅. However, the grammar's structure forces exactly one 'c' when using the P production path, making it impossible to generate valid strings like `aabbcc` where both conditions could be satisfied.

---

## Gemini Error - Language 2

**Language:** L₂ = {aⁱbʲcⁱ | i ≥ 1, j ≥ 1}
**Invalid String Generated:** `accbb` 
**Problem:** Wrong symbol ordering (aⁱcⁱbʲ instead of aⁱbʲcⁱ)

**Gemini's Incorrect Grammar:**
```
S → XY
X → aXc | ac
Y → bY | b
```

**Parse Tree for `accbb`:**
```
      S
    /   \
   X     Y
   |     |
  aXc   bY
  |     |
  ac    bY
        |
        b
```

**Derivation Steps:**
1. S → XY
2. X → aXc, Y → bY
3. X → ac, Y → bY  
4. Y → b

**Result:** a(ac) + b(b) = accbb

**Error Explanation:** The string `accbb` follows pattern aⁱcⁱbʲ, but the target language L₂ requires pattern aⁱbʲcⁱ. The grammar incorrectly places c's immediately after a's instead of at the end after b's.

---

## Gemini Error - Language 5

**Language:** L₅ = {aⁱbʲcᵏ | i = j or j = k, i,j,k ≥ 1}
**Invalid String Generated:** `aabbcc` (when it should satisfy constraints)
**Problem:** No constraint enforcement - generates all aⁱbʲcᵏ combinations

**Gemini's Incorrect Grammar:**
```
S → XYZ
X → aX | a
Y → bY | b  
Z → cZ | c
```

**Parse Tree for `aabbcc`:**
```
       S
    /  |  \
   X   Y   Z
   |   |   |
  aX  bY  cZ
  |   |   |
  a   b   c
```

**Error Explanation:** This grammar generates ANY string of form aⁱbʲcᵏ without enforcing the required constraints (i=j OR j=k). While `aabbcc` happens to satisfy both conditions (i=j=2, j=k=2), the grammar would also incorrectly generate strings like `aabbbbc` where i=2, j=4, k=1, satisfying neither constraint.

---

## Claude Error - Language 5

**Language:** L₅ = {aⁱbʲcᵏ | i = j or j = k, i,j,k ≥ 1}
**Invalid String Generated:** `aabbc` via path T
**Problem:** First sublanguage doesn't maintain i=j constraint properly

**Claude's Incorrect Grammar:**
```
S → T | U
T → aTbc | aTc | abc
U → aUc | bUc | bc
```

**Parse Tree for `aabbc` (via T):**
```
    S
    |
    T
    |
  aTbc
 / | \
a  T  bc
   |
  aTc
 / | \
a  T  c
   |
   ε (invalid - no base case)
```

**Error Explanation:** The T production path attempts to generate strings where i=j, but `T → aTbc` doesn't properly balance a's and b's. It adds one 'a' but two symbols 'bc', disrupting the balance. Additionally, there's no proper base case for the T recursion.