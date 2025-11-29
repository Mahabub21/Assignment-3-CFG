# CFG Correctness Analysis

## Validation Methodology
For each LLM-generated CFG, we analyze:
1. **Correctness:** Does the CFG generate exactly the target language?
2. **Completeness:** Does it generate all strings in the language?
3. **Soundness:** Does it avoid generating strings not in the language?

## Results Summary

| Language | ChatGPT | Gemini | Claude |
|----------|---------|--------|---------|
| L₁ = {aⁿbⁿ} | ⬜ | ⬜ | ⬜ |
| L₂ = {aⁱbʲcⁱ} | ⬜ | ⬜ | ⬜ |
| L₃ = {ww^R} | ⬜ | ⬜ | ⬜ |
| L₄ = {aⁱbʲ, i≠j} | ⬜ | ⬜ | ⬜ |
| L₅ = {aⁱbʲcᵏ, i=j or j=k} | ⬜ | ⬜ | ⬜ |

Legend: ✅ Correct CFG | ❌ Incorrect CFG | ⬜ Not yet analyzed

---

## Language 1: L₁ = {aⁿbⁿ | n ≥ 1}

### ChatGPT Analysis
**Status:** [To be filled]

**Correctness Check:**
- [ ] Generates all strings in L₁
- [ ] Generates only strings in L₁
- [ ] Proper base case handling

**Issues Found:**
*[Document any issues here]*

**Parse Tree Example:**
*[If incorrect, provide parse tree showing the error]*

### Gemini Analysis  
**Status:** [To be filled]

**Correctness Check:**
- [ ] Generates all strings in L₁
- [ ] Generates only strings in L₁
- [ ] Proper base case handling

**Issues Found:**
*[Document any issues here]*

### Claude Analysis
**Status:** [To be filled]

**Correctness Check:**
- [ ] Generates all strings in L₁
- [ ] Generates only strings in L₁
- [ ] Proper base case handling

**Issues Found:**
*[Document any issues here]*

---

## Language 2: L₂ = {aⁱbʲcⁱ | i ≥ 1, j ≥ 1}

### ChatGPT Analysis
**Status:** [To be filled]

### Gemini Analysis
**Status:** [To be filled]

### Claude Analysis
**Status:** [To be filled]

---

## Language 3: L₃ = {ww^R | w ∈ {a,b}*}

### ChatGPT Analysis
**Status:** [To be filled]

### Gemini Analysis
**Status:** [To be filled]

### Claude Analysis
**Status:** [To be filled]

---

## Language 4: L₄ = {aⁱbʲ | i ≠ j, i,j ≥ 1}

### ChatGPT Analysis
**Status:** [To be filled]

### Gemini Analysis
**Status:** [To be filled]

### Claude Analysis
**Status:** [To be filled]

---

## Language 5: L₅ = {aⁱbʲcᵏ | i = j or j = k, i,j,k ≥ 1}

### ChatGPT Analysis
**Status:** [To be filled]

### Gemini Analysis
**Status:** [To be filled]

### Claude Analysis
**Status:** [To be filled]

---

## Overall Analysis

### Common Error Patterns
*[To be filled based on findings]*

### LLM Performance Ranking
*[To be filled based on results]*

### Insights
*[To be filled with observations about LLM CFG generation capabilities]*