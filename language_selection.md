# Language Selection for CFG Analysis

## Selected Languages

### Language 1: L₁ = {aⁿbⁿ | n ≥ 1}
**Description:** Strings with equal numbers of a's followed by equal numbers of b's
**Complexity:** Context-free (classic CFG example)
**Selected for:** Fundamental CFG pattern

### Language 2: L₂ = {aⁱbʲcⁱ | i ≥ 1, j ≥ 1}
**Description:** Strings where number of a's equals number of c's, with at least one b in between
**Complexity:** Context-free
**Selected for:** Classic CFG pattern with nested structure

### Language 3: L₃ = {ww^R | w ∈ {a,b}*}
**Description:** Palindromes over alphabet {a,b}
**Complexity:** Context-free
**Selected for:** Recursive structure testing

### Language 4: L₄ = {aⁱbʲ | i ≠ j, i,j ≥ 1}
**Description:** Strings with unequal numbers of a's and b's
**Complexity:** Context-free (complement of aⁱbⁱ)
**Selected for:** Testing complement understanding

### Language 5: L₅ = {aⁱbʲcᵏ | i = j or j = k, i,j,k ≥ 1}
**Description:** Strings where either a-count equals b-count OR b-count equals c-count
**Complexity:** Context-free
**Selected for:** Union of two CFLs

## Booking Status
- [ ] Check Google Sheet availability
- [ ] Book selected languages
- [ ] Confirm uniqueness

## Notes
- Languages chosen to test different CFG concepts
- Mix of possible and impossible CFG constructions
- Varying levels of complexity to challenge LLMs