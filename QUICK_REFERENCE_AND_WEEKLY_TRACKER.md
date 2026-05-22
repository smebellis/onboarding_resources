```dg-audio-note 
title: Audio Note - 2026-05-22T14-58-08.727Z
audioSrc: /audio/AudioNote-2026-05-22T14-58-08.727Z.webm
transcript: 1, 2, 3, testing, 4, 5, 6. And we're not going to do progress as we go. So I was just going to talk and roll. Okay.
```
# Quick Reference Card & Weekly Tracker

## QUICK REFERENCE: The 5 Phases (Print This)

```
╔═══════════════════════════════════════════════════════════════════════════╗
║        SOCRATIC CODE WALKTHROUGH — 30 MINUTE FRAMEWORK                    ║
╚═══════════════════════════════════════════════════════════════════════════╝

PHASE 1: SURFACE (5 min)
────────────────────────
□ What is this called?
□ What does it do? (1 sentence)
□ Who calls it?
□ What does it call?
□ Why does it exist?

PHASE 2: SIGNATURE (5 min)
──────────────────────────
□ What does it need? (constructor/params)
□ What are the input types?
□ What does it return?
□ What public methods exist?
□ What can go wrong?

PHASE 3: ENGLISH (10 min)
─────────────────────────
□ Narrate each line in plain words
□ Write down what happens
□ Identify key observations
□ (If stuck on a line → look it up)

PHASE 4: WHAT-IF (7 min)
────────────────────────
□ What if [edge case 1]?
□ What if [edge case 2]?
□ What if [edge case 3]?
□ Why does it do X instead of Y?

PHASE 5: TEAM QUESTIONS (3 min)
───────────────────────────────
□ Priority 1: Blocks understanding
□ Priority 2: Nice to know
□ Next steps: What will I do with this?

═══════════════════════════════════════════════════════════════════════════
TOTAL TIME: ~30 minutes per function
GOAL: Answer all questions without opening Claude (except for syntax)
═══════════════════════════════════════════════════════════════════════════
```

---

## Weekly Learning Log Template

Use this every week to track your progress. Print it or keep it in a note.

```
╔═══════════════════════════════════════════════════════════════════════════╗
║                     WEEKLY LEARNING LOG                                   ║
╚═══════════════════════════════════════════════════════════════════════════╝

WEEK OF: ________________

MONDAY
──────
Code studied: ________________
Time spent: _____ min
Questions generated: 
  1. _________________________________
  2. _________________________________
Difficulty: □ Easy  □ Medium  □ Hard

TUESDAY
───────
Code studied: ________________
Time spent: _____ min
Questions generated: 
  1. _________________________________
  2. _________________________________
Difficulty: □ Easy  □ Medium  □ Hard

WEDNESDAY
─────────
Code studied: ________________
Time spent: _____ min
Questions generated: 
  1. _________________________________
  2. _________________________________
Difficulty: □ Easy  □ Medium  □ Hard

THURSDAY
────────
Code studied: ________________
Time spent: _____ min
Questions generated: 
  1. _________________________________
  2. _________________________________
Difficulty: □ Easy  □ Medium  □ Hard

FRIDAY LEARNING DEEP-DIVE
──────────────────────────
Topic I'm diving into: _____________________________
Time invested: _____ min
Key insight: ________________________________________
  ___________________________________________________

TOP QUESTION TO ASK TEAM THIS WEEK
───────────────────────────────────
Priority question: __________________________________
  ___________________________________________________

New concepts I learned this week:
  1. _________________________________
  2. _________________________________
  3. _________________________________

═══════════════════════════════════════════════════════════════════════════
REFLECTION: What's getting easier? What's still hard?
───────────────────────────────────────────────────────

Easier: _____________________________________________________
Still hard: _________________________________________________

Next week focus: ____________________________________________
═══════════════════════════════════════════════════════════════════════════
```

---

## Daily Checklist (Copy to Your Calendar)

### Monday–Thursday (20–30 min each day)

```
☐ Pick code to study (related to this week's work)
☐ Read file/function name and docstring (Phase 1)
☐ Trace what calls it / what it calls
☐ Read the signature, no implementation yet (Phase 2)
☐ Read the body line by line (Phase 3)
☐ Narrate it in plain English
☐ Ask what-if questions (Phase 4)
☐ Write down team questions (Phase 5)
☐ Save walkthrough to file
☐ Take a break
```

### Friday (20 min)

```
☐ Review this week's walkthroughs
☐ Pick the most important question
☐ Ask it in Slack or standup
☐ Spend 10 min reading about the concept if time permits
☐ Update learning log with new concepts
```

---

## Weekly Integration Plan

**How to use this in your actual job:**

### Week 1–2 (Foundation)
- Monday: Study 1 function from your codebase
- Tuesday: Study another function
- Wednesday: Study a third function
- Thursday: Spend 20 min reading docs about the pattern
- Friday: Ask 1 good question in Slack

**Expected outcome:** You understand 3 functions + found 5 good questions

### Week 3–4 (Applying Knowledge)
- Monday: Study function A from your current story
- Tuesday: Study function B that A depends on
- Wednesday: Study function C that calls A
- Thursday: Trace the whole flow (A → B → C)
- Friday: Write a small piece of code that extends one of these functions

**Expected outcome:** You can read the full call chain + make small changes

### Week 5+ (Independence)
- Start with your actual story/task first
- Spend 15 min mapping which code you need to modify
- Do Socratic walkthrough on the relevant functions
- Then write your code with 80% independence

**Expected outcome:** You need Claude less; you ship features

---

## Tracking Your Independence

Use this to measure your progress over 8 weeks:

```
Week 1:   0% independent,  100% needing help
Week 2:   10% independent,  90% needing help
Week 3:   20% independent,  80% needing help
Week 4:   30% independent,  70% needing help
Week 5:   40% independent,  60% needing help
Week 6:   60% independent,  40% needing help
Week 7:   75% independent,  25% needing help
Week 8:   85% independent,  15% needing help

TARGET BY END OF MONTH 3: 90% independent
```

Each week, estimate: "What % of my code did I write without opening Claude for a full solution?"

---

## The 5-Phase Cheat Sheet (Hang This On Your Monitor)

```
╔═══════════════════════════════════════════════════════════════════════════╗
║ PHASE 1: WHAT IS IT?        | PHASE 4: WHAT COULD GO WRONG?              ║
║ • Name                       | • What if X is null/empty?                 ║
║ • One-sentence purpose       | • What if Y fails?                         ║
║ • Who calls it              | • Why do it this way, not that way?        ║
║ • What it calls             |                                            ║
║ • Why it exists             | PHASE 5: ASK THE TEAM                      ║
║                             | • Priority 1: Blocks me                    ║
║ PHASE 2: THE CONTRACT       | • Priority 2: Nice to know                 ║
║ • What does it need?        | • What will I do with this?                ║
║ • What types go in?         |                                            ║
║ • What comes out?           | ═══════════════════════════════════════════ ║
║ • How can it fail?          | TIME: 30 min | GOAL: No Claude              ║
║                             | (except for syntax lookups)                 ║
║ PHASE 3: EXPLAIN IT         |                                            ║
║ • Read line by line         |                                            ║
║ • Narrate in plain English  |                                            ║
║ • Write it down             |                                            ║
║ • Note patterns             |                                            ║
╚═══════════════════════════════════════════════════════════════════════════╝
```

---

## Sample Filled-In Log (For Reference)

```
WEEK OF: May 20, 2025

MONDAY
Code studied: PaymentProcessor.process_payment()
Time spent: 25 min
Questions generated:
  1. Why convert dollars to cents before calling Stripe?
  2. Should we validate amount > 0?
Difficulty: Medium

TUESDAY
Code studied: OrderRepository.get_order_by_id()
Time spent: 20 min
Questions generated:
  1. What does the database return when no rows found?
  2. Should we differentiate "not found" vs "database error"?
Difficulty: Easy

WEDNESDAY
Code studied: CheckoutService.finalize_order()
Time spent: 30 min
Questions generated:
  1. Why doesn't it validate customer data first?
  2. What happens if payment fails mid-charge?
Difficulty: Hard

THURSDAY
Code studied: StripeClient (wrapper class)
Time spent: 25 min
Questions generated:
  1. Does this handle API rate limiting?
Difficulty: Medium

FRIDAY LEARNING DEEP-DIVE
Topic: Repository Pattern and dependency injection
Time: 15 min
Key insight: The Repository pattern hides database details from the rest
of the application, making it testable and replaceable.

TOP QUESTION TO ASK THIS WEEK
"I read process_payment and see it converts dollars to cents. Is that
specific to Stripe's API, or a general requirement for payment processing?"

New concepts learned:
  1. Dependency injection in constructors
  2. Try-catch patterns for API calls
  3. Return None vs. throw exception for "not found" cases

REFLECTION
Easier: Reading functions, understanding the happy path
Still hard: Tracing how errors propagate through multiple layers
Next week: Focus on error handling patterns
```

---

## Pro Tips

### Tip 1: Create a Template File
Save this to your computer:
```
# Socratic Code Walkthrough

File/Function: 
Date: 

## Phase 1: Surface
- What is it?
- What does it do?
- Who calls it?
- What does it call?
- Why exists?

[... repeat for all phases ...]
```

Copy it for each code study. Fast to fill.

### Tip 2: Keep a Glossary
As you learn, write down:
```
GLOSSARY OF TERMS (Build this over time)

Dependency Injection: Passing objects a function needs as parameters,
instead of creating them inside. Reason: makes testing easier.

Repository Pattern: A class that handles all database queries for one
entity (e.g., OrderRepository gets all Order data). Reason: hides DB
details from rest of app.

[... add more as you encounter them ...]
```

### Tip 3: Use a Timer
Set a phone timer for each phase. It keeps you moving and prevents
getting stuck on one function for 2 hours.

### Tip 4: Review Before Moving On
After Phase 3 (English), re-read your narration. If it doesn't make sense,
you're missing something. Go back and read the code again.

### Tip 5: Mark Patterns
When you see a pattern repeated (e.g., "convert to cents", "validate input"),
mark it. Next time you see it, you'll recognize it immediately.

---

## What Success Looks Like

By week 4, you should be:
- ✓ Finishing walkthroughs in 25–30 min (not longer)
- ✓ Writing clear, specific questions for your team
- ✓ Understanding how functions connect together
- ✓ Able to predict edge cases (Phase 4)
- ✓ Needing Claude less for code comprehension

By week 8, you should be:
- ✓ Shipping small features independently
- ✓ Using Claude for specific syntax/API questions only
- ✓ Asking your team smart questions
- ✓ Recognizing patterns from previous walkthroughs
- ✓ Diving into new code with confidence

---

## One More Thing

**Don't skip Phase 3 (English Narration).**

This is the phase that separates people who *read* code from people who
*understand* it. Your brain needs to convert the code into words. That's
where real comprehension happens.

Write it down. Read it aloud. Explain it to your rubber duck.

The extra 10 minutes you spend here saves you hours of confusion later.

---

Good luck. You've got this. 🚀
