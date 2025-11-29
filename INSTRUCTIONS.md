# Instructions for Completing the Assignment

## Step-by-Step Completion Guide

### Phase 1: Language Booking ✅ NEXT STEP
1. **Access the Booking Sheet**
   - Open: https://docs.google.com/spreadsheets/d/1Ndp-Pt6KdZ1svxbLetKwYlwdAiSuWMCizRjH9f1tAyY/edit?usp=sharing
   - Check if your selected languages are available
   - Book them by adding your name/details

2. **Update Booking Confirmation**
   - Fill in `booking_confirmation.md` with your booking details
   - Mark languages as booked and add any reference numbers

### Phase 2: LLM Testing 🔄 READY TO START
1. **Test ChatGPT**
   - Go to chat.openai.com
   - For each language, use exact prompt: "Construct a CFG for the following language: [Language Definition]."
   - Copy responses into `llm_responses/chatgpt_responses.md`

2. **Test Google Gemini**  
   - Go to gemini.google.com
   - Use same exact prompts
   - Record responses in `llm_responses/gemini_responses.md`

3. **Test Claude**
   - Go to claude.ai
   - Use same exact prompts  
   - Record responses in `llm_responses/claude_responses.md`

### Phase 3: CFG Validation 📋 READY TO START
1. **Analyze Each Response**
   - Check if the CFG correctly generates the target language
   - Test with sample strings
   - Identify any incorrect strings generated

2. **Create Parse Trees**
   - For any incorrect CFGs, create parse trees showing the errors
   - Save parse tree diagrams in `validation/parse_trees/`
   - Document in `validation/correctness_analysis.md`

3. **Update Analysis**
   - Fill in the correctness analysis for each model
   - Update the summary table with ✅/❌ results

### Phase 4: Final Report 📝 READY FOR COMPLETION
1. **Complete the Final Report**
   - Fill in all performance statistics
   - Add insights and conclusions  
   - Include recommendations

2. **Review and Submit**
   - Check all files are complete
   - Verify CFGs are correct
   - Ensure all LLM responses are documented

## Exact Prompts to Use

Copy these exactly for each LLM:

### For Language 1:
```
Construct a CFG for the following language: L₁ = {aⁿbⁿ | n ≥ 1}.
```

### For Language 2:  
```
Construct a CFG for the following language: L₂ = {aⁱbʲcⁱ | i ≥ 1, j ≥ 1}.
```

### For Language 3:
```
Construct a CFG for the following language: L₃ = {ww^R | w ∈ {a,b}*}.
```

### For Language 4:
```
Construct a CFG for the following language: L₄ = {aⁱbʲ | i ≠ j, i,j ≥ 1}.
```

### For Language 5:
```
Construct a CFG for the following language: L₅ = {aⁱbʲcᵏ | i = j or j = k, i,j,k ≥ 1}.
```

## Quality Check Guidelines

### CFG Validation Checklist
For each LLM response, verify:
- [ ] Grammar has proper format (non-terminals, terminals, start symbol, productions)
- [ ] Productions are syntactically correct
- [ ] Grammar generates required strings
- [ ] Grammar doesn't generate invalid strings  
- [ ] Base cases are handled correctly
- [ ] Recursive cases work properly

### Error Documentation Requirements
When CFG is incorrect:
- [ ] Identify specific invalid string  
- [ ] Show parse tree for invalid string
- [ ] Explain why it violates language definition
- [ ] Be clear and detailed in explanation

## File Organization Check
Ensure all files are properly completed:
- [ ] `README.md` - Project overview ✅
- [ ] `language_selection.md` - Language choices ✅  
- [ ] `languages/language_*.md` - CFG designs ✅
- [ ] `llm_responses/*.md` - LLM outputs ⬜
- [ ] `validation/correctness_analysis.md` - Validation ⬜
- [ ] `final_report.md` - Complete analysis ⬜
- [ ] `booking_confirmation.md` - Booking details ⬜

Ready to proceed with language booking and LLM testing!