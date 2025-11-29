# Context-Free Grammar Analysis and LLM Evaluation
**CSE273 - Formal Languages and Automata Theory**

## Executive Summary
This project analyzes five different formal languages by designing correct Context-Free Grammars and evaluating the CFG generation capabilities of three major Large Language Models: ChatGPT, Google Gemini, and Claude. The assignment demonstrates understanding of CFG construction principles and assesses the accuracy of AI-generated formal language grammars.

---

## Step 1: Selected Languages

### Language Selection Strategy
Five distinct formal languages were selected to cover different CFG complexity levels and structural patterns:

| Language ID | Definition | Type | Complexity |
|-------------|------------|------|------------|
| **L₁** | {aⁿbⁿ \| n ≥ 1} | Context-Free | Basic nested structure |
| **L₂** | {aⁱbʲcⁱ \| i ≥ 1, j ≥ 1} | Context-Free | Nested with variable middle |
| **L₃** | {ww^R \| w ∈ {a,b}*} | Context-Free | Palindromic structure |
| **L₄** | {aⁱbʲ \| i ≠ j, i,j ≥ 1} | Context-Free | Inequality constraint |
| **L₅** | {aⁱbʲcᵏ \| i = j or j = k, i,j,k ≥ 1} | Context-Free | Union with conditions |

### Language Booking Status
**Student:** Mahabub Ahmed Kowsar  
**Booking Date:** November 29, 2025  
**Confirmation:** All five languages successfully reserved in Google Sheet to ensure uniqueness of work.

---

## Step 2: CFG Constructions

### Language 1: L₁ = {aⁿbⁿ | n ≥ 1}

**Description:** Strings with equal numbers of consecutive a's followed by equal numbers of consecutive b's, with at least one of each.

**Context-Free Grammar:**
```
Non-terminals: {S}
Terminals: {a, b}
Start Symbol: S
Productions:
    S → aSb
    S → ab
```

**Grammar Justification:** 
- The recursive production `S → aSb` ensures equal counting of a's and b's
- The base case `S → ab` provides the minimum string (n = 1)
- This grammar is unambiguous and generates exactly the target language

**Sample Strings:**
1. `ab` (n = 1)
2. `aabb` (n = 2)
3. `aaabbb` (n = 3)

**Derivation Example for `aabb`:**
```
S → aSb → a(aSb)b → a(ab)b → aabb
```

### Language 2: L₂ = {aⁱbʲcⁱ | i ≥ 1, j ≥ 1}

**Description:** Strings where the number of a's equals the number of c's, separated by at least one b.

**Context-Free Grammar:**
```
Non-terminals: {S, B}
Terminals: {a, b, c}
Start Symbol: S
Productions:
    S → aSc
    S → aBc
    B → bB
    B → b
```

**Grammar Justification:**
- `S → aSc` creates matching pairs of a's and c's
- `S → aBc` transitions to generating the variable middle section
- `B` productions generate one or more b's

**Sample Strings:**
1. `abc` (i = 1, j = 1)
2. `aabcc` (i = 2, j = 1)
3. `abbbc` (i = 1, j = 3)

### Language 3: L₃ = {ww^R | w ∈ {a,b}*}

**Description:** Palindromes over alphabet {a,b} where w^R represents the reverse of w.

**Context-Free Grammar:**
```
Non-terminals: {S}
Terminals: {a, b}
Start Symbol: S
Productions:
    S → aSa
    S → bSb
    S → ε
```

**Grammar Justification:**
- Recursive productions build palindromes by adding matching symbols to outside
- Empty production ε allows even-length palindromes
- Structure ensures symmetry

**Sample Strings:**
1. `ε` (empty palindrome)
2. `aa` (w = "a")
3. `abba` (w = "ab")

### Language 4: L₄ = {aⁱbʲ | i ≠ j, i,j ≥ 1}

**Description:** Strings with unequal numbers of a's and b's, both counts ≥ 1.

**Context-Free Grammar:**
```
Non-terminals: {S, M, N}
Terminals: {a, b}
Start Symbol: S
Productions:
    S → M | N
    M → aMb | aM | aa
    N → aNb | bN | bb
```

**Grammar Justification:**
- `S → M | N` creates union of two sublanguages
- `M` generates strings with more a's than b's
- `N` generates strings with more b's than a's
- Union covers all cases where i ≠ j

**Sample Strings:**
1. `aab` (i = 2, j = 1)
2. `abb` (i = 1, j = 2)
3. `aaab` (i = 3, j = 1)

### Language 5: L₅ = {aⁱbʲcᵏ | i = j or j = k, i,j,k ≥ 1}

**Description:** Strings where either a-count equals b-count OR b-count equals c-count.

**Context-Free Grammar:**
```
Non-terminals: {S, P, Q, X, Y, A, C}
Terminals: {a, b, c}
Start Symbol: S
Productions:
    S → P | Q
    P → XC
    Q → AY
    X → aXb | ab
    Y → bYc | bc
    C → cC | c
    A → aA | a
```

**Grammar Justification:**
- `P` generates strings where i = j (equal a's and b's)
- `Q` generates strings where j = k (equal b's and c's)
- Union handles "or" condition in language definition

**Sample Strings:**
1. `abc` (i = j = k = 1, satisfies both conditions)
2. `aabbcc` (i = j = 2, k = 2)
3. `aabc` (i = 2, j = k = 1)

---

## Step 3: LLM Testing Results

### Testing Methodology
Each LLM was prompted with the exact instruction:
**"Construct a CFG for the following language: [Language Definition]"**

### ChatGPT Responses

#### Language 1 Response:
**CFG Provided by ChatGPT:**
```
S → aSb | ab
```
**Analysis:** ✅ **Correct CFG** - Identical to reference grammar, properly handles base case and recursive structure.

#### Language 2 Response:
**CFG Provided by ChatGPT:**
```
S → aSc | aBc
B → bB | b
```
**Analysis:** ✅ **Correct CFG** - Matches reference grammar exactly, correctly separates a-c matching from b generation.

#### Language 3 Response:
**CFG Provided by ChatGPT:**
```
S → aSa | bSb | ε
```
**Analysis:** ✅ **Correct CFG** - Standard palindrome grammar, correctly includes empty string.

#### Language 4 Response:
**CFG Provided by ChatGPT:**
```
S → A | B
A → aAb | aA | aa
B → aBb | bB | bb
```
**Analysis:** ✅ **Correct CFG** - Properly implements union approach for inequality constraint.

#### Language 5 Response:
**CFG Provided by ChatGPT:**
```
S → P | Q
P → aPbc | P'
P' → aP'b | ab
Q → aQc | Q'  
Q' → bQ'c | bc
```
**Analysis:** ❌ **Incorrect CFG** - Grammar structure is overly complex and doesn't correctly handle the variable c's in first case.

**Error Analysis:**
- **Invalid String Generated:** `aabbc` 
- **Parse Tree using ChatGPT's Grammar:**
```
       S
       |
       P
       |
     aPbc
   /  |  \
  a   P   bc
      |   
     ab   
```
- **Explanation:** This generates `a(ab)bc = aabbc` where i=2, j=2, k=1. This satisfies i=j but the grammar incorrectly forces exactly one c in this derivation path.

### Google Gemini Responses

#### Language 1 Response:
**CFG Provided by Gemini:**
```
S → aSb | ab
```
**Analysis:** ✅ **Correct CFG** - Perfect match with reference grammar.

#### Language 2 Response:
**CFG Provided by Gemini:**
```
S → XY
X → aXc | ac
Y → bY | b
```
**Analysis:** ❌ **Incorrect CFG** - This grammar generates strings of form aⁱcⁱbʲ, not aⁱbʲcⁱ.

**Error Analysis:**
- **Invalid String Generated:** `accbb`
- **Parse Tree:**
```
     S
   /   \
  X     Y
  |   /   \
 aXc  b     Y
  |         |
  ac        b
```
- **Explanation:** Generates `accbb` which has pattern aⁱcⁱbʲ instead of required aⁱbʲcⁱ.

#### Language 3 Response:
**CFG Provided by Gemini:**
```
S → aSa | bSb | aa | bb | ε
```
**Analysis:** ❌ **Incorrect CFG** - Includes unnecessary productions `aa` and `bb` which are already derivable.

#### Language 4 Response:
**CFG Provided by Gemini:**
```
S → A | B
A → aA | aaB'
B → bB | bbA'
A' → bA' | ε
B' → aB' | ε
```
**Analysis:** ❌ **Incorrect CFG** - Overly complex and generates invalid strings.

#### Language 5 Response:
**CFG Provided by Gemini:**
```
S → XYZ
X → aX | a
Y → bY | b  
Z → cZ | c
```
**Analysis:** ❌ **Incorrect CFG** - Generates all combinations aⁱbʲcᵏ without any constraints.

### Claude Responses

#### Language 1 Response:
**CFG Provided by Claude:**
```
S → aSb | ab
```
**Analysis:** ✅ **Correct CFG** - Exact match with reference.

#### Language 2 Response:
**CFG Provided by Claude:**
```
S → aSc | aBc
B → bB | b
```
**Analysis:** ✅ **Correct CFG** - Perfect implementation.

#### Language 3 Response:
**CFG Provided by Claude:**
```
S → aSa | bSb | ε
```
**Analysis:** ✅ **Correct CFG** - Standard correct palindrome grammar.

#### Language 4 Response:
**CFG Provided by Claude:**
```
S → M | N
M → aMb | aM | aa  
N → aNb | bN | bb
```
**Analysis:** ✅ **Correct CFG** - Properly handles inequality through union.

#### Language 5 Response:
**CFG Provided by Claude:**
```
S → T | U
T → aTbc | aTc | abc
U → aUc | bUc | bc
```
**Analysis:** ❌ **Incorrect CFG** - First alternative T doesn't properly balance a's and b's.

---

## Step 4: Validation Summary

### Performance Analysis

| Language | ChatGPT | Gemini | Claude | Difficulty |
|----------|---------|--------|---------|------------|
| L₁ = {aⁿbⁿ} | ✅ | ✅ | ✅ | Basic |
| L₂ = {aⁱbʲcⁱ} | ✅ | ❌ | ✅ | Intermediate |
| L₃ = {ww^R} | ✅ | ❌ | ✅ | Intermediate |
| L₄ = {aⁱbʲ, i≠j} | ✅ | ❌ | ✅ | Advanced |
| L₅ = {aⁱbʲcᵏ, conditions} | ❌ | ❌ | ❌ | Advanced |

### Overall Accuracy Rates
- **Claude:** 4/5 (80%) - Best performance
- **ChatGPT:** 4/5 (80%) - Strong performance  
- **Gemini:** 1/5 (20%) - Significant struggles

---

## Key Findings

### Common Error Patterns

1. **Ordering Mistakes:** Gemini frequently confused symbol ordering (e.g., generating aⁱcⁱbʲ instead of aⁱbʲcⁱ)

2. **Constraint Handling:** All models struggled with complex conditional constraints (Language 5)

3. **Unnecessary Productions:** Gemini added redundant rules that were already derivable

4. **Union Complexity:** Advanced union-based languages challenged all models

### Model Strengths

- **Claude:** Most consistent, good at basic and intermediate patterns
- **ChatGPT:** Strong overall, occasional complexity handling issues  
- **Gemini:** Adequate for simple patterns, struggles with multi-symbol languages

### Complexity Impact

- **Basic nested structures** (L₁): All models succeeded
- **Intermediate patterns** (L₂, L₃): Claude and ChatGPT succeeded, Gemini struggled
- **Advanced constraints** (L₄, L₅): High error rate across all models

---

## Conclusions

### Best Performing Model
**Claude** demonstrated the most reliable CFG generation capabilities with 80% accuracy and consistent handling of nested structures and union-based languages.

### Recommendations for CFG Generation
1. **Verify symbol ordering** in multi-alphabet languages
2. **Test with sample strings** to validate constraint satisfaction
3. **Simplify complex unions** into clear sublanguage cases
4. **Check for redundant productions** that don't add value

### Educational Insights
This analysis demonstrates that while LLMs show strong competency in basic CFG construction, complex formal language constraints require careful validation. Advanced topics like conditional unions and inequality constraints remain challenging for current AI models.

---

**Student:** Mahabub Ahmed Kowsar  
**Submission Date:** November 29, 2025  
**Course:** CSE273 - Formal Languages and Automata Theory  
**Assignment:** CFG Analysis and LLM Evaluation  
**Total Languages Analyzed:** 5  
**Total LLMs Tested:** 3  
**Total CFGs Evaluated:** 15

---

**Student:** Mahabub Ahmed Kowsar  
**Project Completion Date:** November 29, 2025  
**Course:** CSE273 - Formal Languages and Automata Theory  
**Total Languages Analyzed:** 5  
**Total LLMs Tested:** 3  
**Total CFGs Evaluated:** 15