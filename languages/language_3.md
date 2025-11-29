# Language 3: L₃ = {ww^R | w ∈ {a,b}*}

## Language Definition
**L₃** = {ww^R | w ∈ {a,b}*}

This language consists of palindromes over the alphabet {a,b}, where w^R represents the reverse of string w.

## Context-Free Grammar

**Non-terminals:** {S}  
**Terminals:** {a, b}  
**Start Symbol:** S  
**Productions:**
```
S → aSa
S → bSb
S → ε
```

## Grammar Explanation
- `S → aSa` builds palindromes with a's on outside
- `S → bSb` builds palindromes with b's on outside  
- `S → ε` allows empty string (even-length palindromes)

## Sample Strings
1. `ε` (empty palindrome)
2. `aa` (w = "a")
3. `bb` (w = "b")
4. `abba` (w = "ab")
5. `baab` (w = "ba")

## Derivation Examples

### String: `abba`
```
S → aSa → a(bSb)a → a(bεb)a → a(bb)a → abba
```

### String: `baab`
```
S → bSb → b(aSa)b → b(aεa)b → b(aa)b → baab
```

## Language Properties
- **Type:** Context-Free Language (Type 2)
- **Structure:** Symmetric/palindromic
- **Recognition:** Stack-based recognition for matching
- **Ambiguity:** Unambiguous grammar
- **Special Note:** Includes empty string