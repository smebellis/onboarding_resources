# CODE WRITING QUICK REFERENCE
## Checklists, Decision Trees, and Integration with Your Walkthroughs

---

## QUICK START: The 4 Phases at a Glance

Print this and tape it to your monitor (below your walkthrough checklist).

```
╔════════════════════════════════════════════════════════════════╗
║                  CODE WRITING RITUAL                           ║
║          (When you get a ticket, follow this)                 ║
╚════════════════════════════════════════════════════════════════╝

GET TICKET
  ↓
PHASE 1: EXPLORE (30 min)
□ Read ticket completely
□ Map the files you'll modify (geography)
□ Do mini-walkthrough on main function
□ Identify edge cases
□ Write down 2–3 questions for later

  ↓
PHASE 2: PLAN (15 min)
□ Identify the specific change (small, focused)
□ Check your walkthrough notes for patterns
□ Write a failing test (TDD)

  ↓
PHASE 3: CODE (30–45 min)
□ Write code to make test pass
□ If stuck: check checklist below
□ Run tests: all pass?
□ Code review yourself (patterns, edge cases, clarity)

  ↓
PHASE 4: VERIFY (10 min)
□ Re-read ticket: all criteria met?
□ Edge cases handled?
□ Ask one person: "Does this look right?"

  ↓
SUBMIT PR

═══════════════════════════════════════════════════════════════
TOTAL TIME: 1.5–2 hours per story (first few weeks)
By week 4: 1–1.5 hours
By month 3: Same speed as senior dev
═══════════════════════════════════════════════════════════════
```

---

## DAILY INTEGRATION: How Walkthroughs Feed Into Code Writing

### Morning (8:00–8:35 AM)
**Socratic Code Walkthrough**
- You understand 1–2 functions deeply
- You identify patterns (error handling, API calls, validation)
- You write down how they work

### Afternoon (Same day, when you get a ticket)
**Use your morning learning**

In PHASE 1 (Explore):
```
Files I'll modify: PaymentService, StripeClient

Wait—I did a walkthrough on PaymentService this morning!
→ I already understand the structure
→ I already know the error handling pattern
→ I already know what it calls (StripeClient)
```

In PHASE 2 (Plan):
```
Pattern I should follow: The try-catch error handling from this morning
Slack logging: I saw this in my walkthrough
Return format: I already know what the function returns
```

In PHASE 3 (Code):
```
When I write code, I copy the pattern from my morning walkthrough
→ Same error handling style
→ Same logging approach
→ Same return format
```

**This is the power of the system.**

Every morning walkthrough is preparation for afternoon code writing.

---

## PHASE 1: EXPLORE (30 min) — The Checklist

```
PHASE 1: EXPLORE
═══════════════════════════════════════════════════════════════

□ TIME: 8:00 minutes (yes, exactly 30)

□ STEP 1: READ TICKET (3 min)
  ✓ What is the ticket asking me to build/fix?
  ✓ What are the acceptance criteria? (list them)
  ✓ Which files will I modify?
  
□ STEP 2: MAP THE CODE (10 min)
  ✓ For each file, write down:
    - What class/function is important?
    - Who calls it?
    - What does it call?
    - Roughly how big is it? (10 lines? 100 lines?)
  
  ✓ Check: Did I walk through any of these functions this morning?
    - If YES → Reference those notes
    - If NO → That's fine, you'll read them now

□ STEP 3: MINI-WALKTHROUGH (15 min)
  ✓ Read the main function you'll modify
  ✓ Phase 1 (Surface) — 3 min
    - What is it called?
    - What does it do?
    - Who calls it?
    - What does it call?
  
  ✓ Phase 2 (Signature) — 2 min
    - What parameters?
    - What return type?
    - What can go wrong?
  
  ✓ Phase 3 (English) — 10 min
    - Read line by line
    - Narrate in plain words
    - (Don't worry about every detail, just flow)

□ END OF PHASE 1: YOU HAVE
  ✓ Clear understanding of what ticket asks
  ✓ Map of which files you'll touch
  ✓ Deep understanding of main function
  ✓ List of edge cases you'll handle
  ✓ 2–3 questions saved for later

═══════════════════════════════════════════════════════════════
NEXT: Move to PHASE 2
```

---

## PHASE 2: PLAN (15 min) — The Checklist

```
PHASE 2: PLAN
═══════════════════════════════════════════════════════════════

□ TIME: 15 minutes (exactly)

□ STEP 1: IDENTIFY THE CHANGE (5 min)
  
  The ticket asks: ___________________________________
  
  Current function does: ___________________________________
  
  To solve it, I need to:
    1. ___________________________________
    2. ___________________________________
    3. ___________________________________
  
  Smallest, most focused change:
     ___________________________________

□ STEP 2: CHECK PATTERNS FROM WALKTHROUGHS (5 min)
  
  This morning I walked through: ___________________
  
  Pattern I should copy:
  ✓ Error handling → I saw this: ___________________
  ✓ API calls → I saw this: ___________________
  ✓ Data validation → I saw this: ___________________
  ✓ Logging → I saw this: ___________________
  
  When I write code, I will follow these patterns.

□ STEP 3: WRITE A FAILING TEST (5 min)
  
  My test name: test____________________________________
  
  What my test expects:
  - Input: ___________________________________
  - Expected output: ___________________________________
  - Edge case: ___________________________________
  
  Write the test code (it will fail, that's good)

□ END OF PHASE 2: YOU HAVE
  ✓ Clear description of change
  ✓ Patterns to follow (from walkthroughs)
  ✓ Failing test that defines "done"
  ✓ Small, focused scope

═══════════════════════════════════════════════════════════════
NEXT: Move to PHASE 3
```

---

## PHASE 3: CODE (30–45 min) — Decision Tree

**You're writing code now. If you get stuck, use this tree:**

```
I'M WRITING CODE AND SOMETHING ISN'T WORKING

  ↓
HOW STUCK AM I?

  ┌─────────────────────────────────────────┐
  │ 1. Code compiles/runs but tests fail    │
  │ 2. I get a specific error message       │
  │ 3. I don't know how to do something     │
  │ 4. I'm not sure which pattern to follow │
  └─────────────────────────────────────────┘

  ↓
FOR EACH TYPE, HERE'S WHAT TO DO:

═════════════════════════════════════════════════════════════

1. CODE RUNS BUT TESTS FAIL
   
   □ Read the test error message carefully
   □ What does it say? ___________________
   □ Open your code and the test side by side
   □ Trace through: Where do they diverge?
   □ Add a print statement or use debugger
   □ Run test again
   
   IF STILL FAILING:
   → Re-read the test (does it test what you think?)
   → Re-read your code (does it do what you think?)
   → Is there an off-by-one error? Type mismatch? None value?
   → 15 min of this usually finds the bug

═════════════════════════════════════════════════════════════

2. I GET A SPECIFIC ERROR MESSAGE

   □ Read the error carefully
   □ What's the error type? (TypeError? NameError? etc)
   □ What line is it on?
   
   COMMON ERRORS:
   □ AttributeError (accessing wrong property)
      → Check variable type, check spelling
   □ TypeError (wrong type)
      → Check what function expects, what you're passing
   □ NameError (variable doesn't exist)
      → Check spelling, check if defined above this line
   □ KeyError (missing key in dict)
      → Check your dict structure
   
   □ Run the code again (sometimes it's a one-off)
   □ Add defensive code:
      if thing is None → handle it
      if type is wrong → handle it
   
   IF STILL STUCK AFTER 10 MIN:
   → Copy the error into Google
   → Someone else has had this
   → Usually in first 3 results

═════════════════════════════════════════════════════════════

3. I DON'T KNOW HOW TO DO SOMETHING

   Examples:
   - "How do I format a string in Python?"
   - "How do I call this API?"
   - "How do I make this function async?"
   
   □ Check your walkthrough notes
     (Did you see this pattern this morning?)
   
   IF YES:
   → Copy that pattern
   → Adapt it to your code
   → Test it
   
   IF NO:
   → Look at existing code in your codebase
       (Find a function that does something similar)
   → Copy the pattern
   → Adapt it to your code
   → Test it
   
   IF CAN'T FIND IT:
   → Google: "[language] how to [thing]"
   → Read the docs for the library
   → StackOverflow usually has the answer

═════════════════════════════════════════════════════════════

4. I'M NOT SURE WHICH PATTERN TO FOLLOW

   Examples:
   - "Should I return None or raise an exception?"
   - "Should I use async or sync?"
   - "Should I validate here or in the controller?"
   
   □ Check your walkthrough notes
     (How did [function X] handle this?)
   
   □ Look at other code in your codebase
     (Is there a consistent pattern?)
   
   IF CONSISTENT PATTERN:
   → Follow it
   
   IF NO CONSISTENT PATTERN:
   → Ask team: "Should I use Pattern A or B here?"
   → Don't overthink—both are probably fine
   
   IF UNSURE AND CAN'T FIND PATTERN:
   → Copy what the walkthrough showed
   → It works, move on
   → You can refactor later if needed

═════════════════════════════════════════════════════════════

NONE OF THOSE HELP?
   
   You've done all the right things (read error, checked notes, 
   looked at existing code, Googled it).
   
   NOW you can ask Claude:
   → "I wrote [code]. I get [error]. What's wrong?"
   → "I'm trying to do [X]. How do I [Y] in [this library]?"
   → "I saw pattern [A] in another function. Should I use it here?"
   
   Ask specifically. Read the answer. Don't copy-paste.

═════════════════════════════════════════════════════════════
```

---

## PHASE 3: CODE — The Checklist

```
PHASE 3: CODE
═══════════════════════════════════════════════════════════════

□ TIME: 30–45 minutes

□ STEP 1: WRITE THE CODE (20–30 min)
  ✓ You have a failing test
  ✓ Write code to make it pass
  ✓ Follow patterns from your walkthrough notes
  ✓ If stuck → use decision tree above
  ✓ Test passes? → Move to Step 2
  ✓ Test fails? → Debug using the tree above

□ STEP 2: RUN YOUR TEST (3 min)
  ✓ Did it pass?
  ✓ YES → Great, move to Step 3
  ✓ NO → Go back to Step 1 (debug)

□ STEP 3: RUN ALL TESTS (3 min)
  ✓ Run full test suite
  ✓ Did you break anything else?
  ✓ NO → Move to Step 4
  ✓ YES → Fix the broken test, re-run, ensure all pass

□ STEP 4: CODE REVIEW YOURSELF (5 min)
  ✓ Read your code top to bottom
  ✓ Does it match patterns you saw this morning?
  ✓ Are error cases handled?
  ✓ Is there a comment explaining anything non-obvious?
  ✓ Could it be simpler?
  ✓ Did you follow team naming conventions?
  
  ✓ If refactoring needed → do it → re-run tests
  ✓ All tests pass? → You're done with Phase 3

□ END OF PHASE 3: YOU HAVE
  ✓ Code that passes your test
  ✓ Code that follows team patterns
  ✓ All tests passing
  ✓ Code reviewed by yourself

═══════════════════════════════════════════════════════════════
NEXT: Move to PHASE 4
```

---

## PHASE 4: VERIFY (10 min) — The Checklist

```
PHASE 4: VERIFY
═══════════════════════════════════════════════════════════════

□ TIME: 10 minutes

□ STEP 1: RE-READ THE TICKET (3 min)
  
  Original ticket asked for:
  1. ___________________________________  ☐ Done?
  2. ___________________________________  ☐ Done?
  3. ___________________________________  ☐ Done?
  
  ALL DONE? → Yes, continue
  SOMETHING MISSING? → Add code, test again

□ STEP 2: TEST YOUR EDGE CASES (5 min)
  
  From your walkthrough, edge cases were:
  1. ___________________________________  ☐ Handled?
  2. ___________________________________  ☐ Handled?
  3. ___________________________________  ☐ Handled?
  
  ALL HANDLED? → Yes, continue
  SOMETHING MISSING? → Add code or test, test again

□ STEP 3: GET INFORMAL APPROVAL (2 min)
  
  Post in Slack (team channel):
  "Here's my [feature/fix]. Before I PR, does this look right?"
  
  [paste diff or link to branch]
  
  Wait for: 👍 or "looks good"
  
  GOT APPROVAL? → Great, PR time
  GOT FEEDBACK? → Apply it, test again, then PR

□ END OF PHASE 4: YOU HAVE
  ✓ Code that solves the ticket completely
  ✓ Edge cases handled
  ✓ Informal approval
  ✓ Ready to submit PR

═══════════════════════════════════════════════════════════════
NOW: SUBMIT YOUR PR
```

---

## Weekly Code Writing Goal

### Week 1
```
Target: 2–3 stories
Difficulty: Simple fixes + small features
Expected time per story: 2–3 hours
Times opening Claude: 2–3 per story (you explore first)
Code passing review first time: 50–60%

Success metric: You complete stories and understand every line
```

### Week 2–3
```
Target: 3–4 stories per week
Difficulty: Mix of small features and bug fixes
Expected time per story: 1.5–2 hours
Times opening Claude: 1 per story (only specific questions)
Code passing review first time: 70–80%

Success metric: You're faster and more confident
```

### Week 4+
```
Target: 4–5 stories per week
Difficulty: Regular work (same as team)
Expected time per story: 1–1.5 hours
Times opening Claude: 0–1 per week (barely needed)
Code passing review first time: 90%+

Success metric: You're independent
```

---

## How to Know You're Improving

### Week 1 Signals
- ✓ You read code before coding (instead of jumping to Claude)
- ✓ You can describe what code does in plain English
- ✓ You recognize patterns from your walkthroughs

### Week 2 Signals
- ✓ You code faster
- ✓ You ask your team smarter questions
- ✓ You break things less often

### Week 3 Signals
- ✓ Code reviews are quicker (less feedback)
- ✓ You catch your own mistakes (Phase 4)
- ✓ You help others understand patterns

### Week 4+ Signals
- ✓ You ship code first try
- ✓ You don't open Claude
- ✓ Someone asks "How do you code so fast?"

---

## Integration Checklist: Every Day

### Morning (8:00–8:35 AM)
```
☐ Do your Socratic walkthrough
☐ Take notes on patterns
☐ Write down edge cases
```

### Afternoon (When you get a story)
```
☐ PHASE 1: Explore (30 min)
☐ PHASE 2: Plan (15 min)
☐ PHASE 3: Code (30–45 min)
☐ PHASE 4: Verify (10 min)
```

### Friday (After standup)
```
☐ Reflect: What patterns did I use this week?
☐ Review: Which walkthroughs helped most?
☐ Update: Monthly independence tracker
```

---

## Print These Two Pages

**On your left monitor:**
```
MORNING (8:00–8:35 AM)
Socratic Code Walkthrough

AFTERNOON (When you get a story)
Code Writing Ritual
```

**Side by side, they're your daily system.**

---

## One More Thing

When you're stuck and tempted to "just ask Claude":

Remember this:

> "I walked through [function X] this morning.
> I saw the error-handling pattern.
> I saw how it calls the API.
> I know what edge cases to handle.
>
> I can solve this.
> Let me try."

And you will.

By week 4, Claude is backup, not primary.
By month 3, you don't need Claude at all.

---

That's it. System on your monitor. Go build.
