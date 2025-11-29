# Language 2: L₂ = {aⁱbʲcⁱ | i ≥ 1, j ≥ 1}

## Language Definition
**L₂** = {aⁱbʲcⁱ | i ≥ 1, j ≥ 1}

This language consists of strings with equal numbers of a's and c's at the beginning and end respectively, separated by at least one b in the middle.

## Context-Free Grammar

**Non-terminals:** {S, B}  
**Terminals:** {a, b, c}  
**Start Symbol:** S  
**Productions:**
```
S → aSc
S → aBc
B → bB
B → b
```

## Grammar Explanation
- `S → aSc` creates equal numbers of a's and c's recursively
- `S → aBc` transitions to generating b's in the middle
- `B → bB` and `B → b` generate one or more b's

## Sample Strings
1. `abc` (i = 1, j = 1)
2. `aabcc` (i = 2, j = 1) 
3. `abbbc` (i = 1, j = 3)
4. `aabbcc` (i = 2, j = 2)

## Derivation Examples

### String: `aabbcc`
```
S → aSc → aa(aBc)cc → aa(bB)cc → aa(bb)cc → aabbcc
```

### String: `abbbc`
```
S → aBc → a(bB)c → a(bbB)c → a(bbb)c → abbbc
```

## Language Properties
- **Type:** Context-Free Language (Type 2)
- **Structure:** Nested with variable middle section
- **Recognition:** Requires pushdown automaton with stack for counting
- **Ambiguity:** Unambiguous grammar