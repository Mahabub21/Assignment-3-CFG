# Alternative Language Options

## RECOMMENDED UNIQUE LANGUAGES FOR MAHABUB

### **More Unique Set (Less Likely to be Taken):**

#### Unique-1: L = {aⁿbᵐcⁿ | n ≥ 1, m ≥ 2}
**Description:** Equal a's and c's, at least 2 b's in middle
**CFG:**
```
S → aSc | aBBc
B → bB | b
```

#### Unique-2: L = {aⁱbʲcᵏ | i = j + k, i,j,k ≥ 1}
**Description:** Number of a's equals sum of b's and c's
**CFG:**
```
S → aSbc | abSc | abcS | abc
```

#### Unique-3: L = {w₁aw₂bw₁ᴿ | w₁,w₂ ∈ {a,b}*}
**Description:** Pattern with 'a' and 'b' markers and palindromic structure
**CFG:**
```
S → XaYbXᴿ
X → aX | bX | ε
Y → aY | bY | ε
Xᴿ → aXᴿ | bXᴿ | ε  (reverse of X)
```

#### Unique-4: L = {aᵢbʲ | i = j + 2, i,j ≥ 1}
**Description:** Number of a's is exactly 2 more than number of b's
**CFG:**
```
S → aaSb | aaab
```

#### Unique-5: L = {aⁿbⁿcᵐdᵐ | n,m ≥ 1}
**Description:** Two independent balanced pairs
**CFG:**
```
S → AB
A → aAb | ab
B → cBd | cd
```

### Alternative Set B: Nested Structures

#### Alt-B1: L = {aⁱbʲaⁱbʲ | i,j ≥ 1}
**Description:** Two identical blocks of aⁱbʲ
**CFG:**
```
S → AA
A → aAb | ab
```

#### Alt-B2: L = {aⁿbⁿcᵐdᵐ | n,m ≥ 1}
**Description:** Equal a's and b's followed by equal c's and d's
**CFG:**
```
S → AB
A → aAb | ab
B → cBd | cd
```

### Alternative Set C: Complex Patterns

#### Alt-C1: L = {aⁱbʲcᵏ | i + k = j, i,j,k ≥ 1}
**Description:** Number of b's equals sum of a's and c's
**CFG:**
```
S → aSbc | abBc | abc
B → bB | b
```

#### Alt-C2: L = {wᴿw | w ∈ {a,b}⁺}
**Description:** String followed by its reverse (even-length palindromes, no empty)
**CFG:**
```
S → aSa | bSb | aa | bb
```

#### Alt-C3: L = {aⁱbʲ | i > j, i,j ≥ 1}
**Description:** Strictly more a's than b's
**CFG:**
```
S → aSb | aS | aa
```

## Quick Selection Strategy

1. **Check the Google Sheet** first for availability
2. **If any primary languages are taken**, select from alternatives above
3. **Mix complexity levels** - choose 1-2 basic, 2-3 intermediate/advanced
4. **Ensure variety** - different grammatical structures

## Updated Language Selection Template

Based on availability, update your selection:

### Final Selected Languages:
1. **L₁:** [Choose from primary or alternatives]
2. **L₂:** [Choose from primary or alternatives]  
3. **L₃:** [Choose from primary or alternatives]
4. **L₄:** [Choose from primary or alternatives]
5. **L₅:** [Choose from primary or alternatives]

### Booking Status:
- [ ] L₁ - Available/Booked
- [ ] L₂ - Available/Booked  
- [ ] L₃ - Available/Booked
- [ ] L₄ - Available/Booked
- [ ] L₅ - Available/Booked

## Next Steps:
1. Check Google Sheet availability
2. Select final 5 languages (primary or alternatives)
3. Update language files with chosen CFGs
4. Proceed with LLM testing