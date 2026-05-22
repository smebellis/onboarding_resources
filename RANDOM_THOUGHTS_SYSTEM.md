# RANDOM THOUGHTS & QUESTIONS SYSTEM
## Capturing and Answering the Ideas That Come to You Throughout the Day

---

## The Problem

You're working, and suddenly you think:
- "How do I trace a function upstream?"
- "Why does this use a queue instead of direct calls?"
- "What's the difference between these two error handling patterns?"
- "How does this data flow through the system?"

**If you ignore it:** You lose the thought, or worse, you get distracted trying to answer it immediately.

**If you interrupt your work to answer it:** You lose focus on your current task.

**The solution:** Capture it, organize it, answer it deliberately.

---

## The System: Three Types of Questions

### Type 1: Immediate Blockers (Answer Now)
**What it is:** A question that prevents you from completing your current story.

**Examples:**
- "How do I call this API?"
- "Why is my test failing?"
- "What does this error message mean?"

**What to do:**
1. Stop and solve it (Google, docs, Claude, ask team)
2. You're blocked anyway, so unblocking is priority
3. Once solved, continue with your work

**Time:** 5–15 minutes

---

### Type 2: Quick Clarifications (Answer Today)
**What it is:** A question that clarifies something you just read, but isn't blocking you.

**Examples:**
- "Why does this function return None instead of throwing?"
- "What's the naming convention for this repo?"
- "Why is there a queue here instead of direct calls?"

**What to do:**
1. Write it down (see "Capture System" below)
2. Answer it when you have a break (lunch, end of day, Friday)
3. It's a quick lookup or quick question to team

**Time:** 5 minutes

**When to answer:**
- Right after work (before leaving for lunch)
- End of day (before standup wraps up)
- Friday (weekly reflection time)

---

### Type 3: Deep Dives (Answer in Walkthrough)
**What it is:** A question that requires reading code to understand, not just a quick lookup.

**Examples:**
- "How do I trace a function upstream to find its entry point?" ← This one
- "What's the complete flow of data from API to database?"
- "How does error handling cascade through these layers?"

**What to do:**
1. Write it down in your "Deep Questions" list
2. Turn it into your next morning **walkthrough**
3. In the walkthrough, answer it by reading relevant code

**When to answer:** Next morning's walkthrough session

**Why this works:** You're already doing 30-min walkthroughs. Use them to answer questions you discovered during the day. Kill two birds with one stone.

---

## The Capture System

### Where to Capture

**Option A: Simple (Recommended for now)**
Keep a text file open: `~/learning-log/daily-questions.txt`

Add to it throughout the day:

```
=== MONDAY, MAY 22 ===

QUICK CLARIFICATIONS:
- Why does OrderRepository return None vs throwing exception?
- Is there a naming convention for private methods?

DEEP DIVES:
- How do I trace a function upstream to find entry point? (Answer in walkthrough)
- What's the complete payment flow from user click to Stripe?

BLOCKERS SOLVED:
- Fixed timeout test (was mocking wrong interface)
```

**Option B: Notion (If you already use it)**
Create a database: "Daily Questions"
- Date (property)
- Question (text)
- Type (Quick / Deep / Blocker)
- Answered? (checkbox)
- Answer/Notes (text)

**Option C: Sticky Notes on Monitor (Lowest Friction)**
Write them down on paper, tape to your monitor. Friday, move to digital.

---

## Your Specific Question: "How Do I Trace a Function Upstream?"

This is a **Type 3 (Deep Dive)** question. Here's how to answer it:

### Step 1: Capture It
Add to your daily questions file:
```
DEEP DIVES:
- How do I trace a function upstream to find entry point?
  Context: Got this idea May 22, want to understand call chains
```

### Step 2: Use It as Tomorrow's Walkthrough
Tomorrow morning (or whenever you encounter code that uses this pattern):

**Instead of:**
"I'll walk through PaymentProcessor this morning"

**Do this:**
"I'll trace PaymentProcessor.process_payment() **upstream** to find what calls it"

### Step 3: Do the Walkthrough (Answer the Question)

**Pick one function you've modified:** PaymentProcessor.process_payment()

**Now trace UPWARD (not downward):**

**Phase 1: Surface - But Upward**
```
What is process_payment() called by?
- CheckoutService.finalize_order() calls it
- What calls CheckoutService.finalize_order()?
- CheckoutController.process_payment() calls it
- What calls CheckoutController.process_payment()?
- HTTP POST /api/checkout route handler calls it
```

**You've traced the entry point:**
```
User click "Pay" 
  → HTTP POST /api/checkout
  → CheckoutController.process_payment()
  → CheckoutService.finalize_order()
  → PaymentProcessor.process_payment()
```

**Phase 2: Signature - Upward**
```
At each step going up, ask:
- What does this function expect as input?
- What does it return?
- How does the layer above use the result?

Example:
PaymentProcessor.process_payment() returns PaymentResult
CheckoutService.finalize_order() expects PaymentResult, checks if success
CheckoutController processes the result, returns HTTP response
```

**Phase 3: English - Trace the Path**
```
User clicks "Pay" on frontend
  ↓
Browser sends HTTP POST /api/checkout with order data
  ↓
CheckoutController receives request, extracts params
  ↓
Calls CheckoutService.finalize_order(order_id, amount, customer_id)
  ↓
CheckoutService creates PaymentProcessor, calls process_payment()
  ↓
PaymentProcessor returns PaymentResult(success=True/False, ...)
  ↓
CheckoutService checks result, either proceeds or returns error
  ↓
CheckoutController receives result, formats as HTTP response
  ↓
Browser receives response, shows success or error to user
```

**You've answered your question.**

Now you know:
✓ How to find what calls a function (use IDE's "Find References")
✓ How to trace upward systematically
✓ How data flows from entry point to the function you're studying
✓ Where to add code if you need to intercept the flow

---

## How to Trace Upstream (The Technique)

### In Your IDE

**To find what calls a function:**

**Method 1: Find References (Best)**
```
Right-click on the function name
→ "Find References" (or Shift+F12 in VS Code)
→ See every place that calls this function
→ Click on each one to see the context
```

**Method 2: Search for Function Name**
```
Ctrl+Shift+F (or Cmd+Shift+F on Mac)
Search: "process_payment("
Results show every place it's called
```

**Method 3: Read the Code**
```
Open the main file
Read imports: "from CheckoutService import finalize_order"
Search for who imports PaymentProcessor
Usually a few places call it
```

### In Your Code (During Walkthrough)

**When you're walking through paymentProcessor.process_payment():**

1. **Read the function signature**
   ```python
   def process_payment(self, order_id: str, amount: float, customer_id: str) -> PaymentResult:
   ```

2. **Ask: "Who would call this with these parameters?"**
   - order_id, amount, customer_id → These come from an order
   - Who has order data? OrderService? CheckoutService?

3. **Search for callers**
   - Right-click → Find References
   - See that CheckoutService.finalize_order() calls it

4. **Open CheckoutService.finalize_order()**
   - Read it
   - Ask: "Who calls this?"
   - Find that CheckoutController calls it

5. **Open CheckoutController**
   - Read the endpoint
   - Ask: "This is the entry point?"
   - Trace back: Is there a route handler? Is there middleware?

6. **Keep going until you hit a route or entry point**
   - HTTP endpoint (route handler)
   - CLI command
   - Scheduled job
   - Message queue listener

---

## Daily Question Workflow

### During the Day

As you work, capture questions:

**9:30 AM - During story work**
```
Random thought: "Why does this function return None instead of throwing?"
Action: Write in daily-questions.txt under QUICK CLARIFICATIONS
Continue working
```

**2:15 PM - Code review**
```
Random thought: "How do I trace functions upstream?"
Action: Write in daily-questions.txt under DEEP DIVES
Continue working
```

**3:45 PM - Stuck on test**
```
Random thought: "Why is this mock not working?"
Action: BLOCKER - Stop and solve now
Google → Read error → Ask team → Fixed
Continue working
```

### End of Day (15 min)

**Before leaving work:**
1. Open daily-questions.txt
2. Answer the QUICK CLARIFICATIONS
   - Most are 2-minute lookups
   - Google, read docs, ask team
   - Mark as "ANSWERED"
3. Review DEEP DIVES
   - Pick one for tomorrow's walkthrough
   - Mark as "WILL ANSWER IN WALKTHROUGH"
4. Update your walkthrough list for next day

Example:
```
=== MONDAY, MAY 22 ===

QUICK CLARIFICATIONS:
✓ Why return None vs throw? (Checked codebase, both patterns used, no strict rule)
✓ Naming convention? (Checked style guide, private methods start with _)

DEEP DIVES:
→ How trace upstream? (WILL WALKTHROUGH: Pick CheckoutController next)
→ Payment flow? (LATER: Save for week 3)

BLOCKERS SOLVED:
✓ Mock interface issue (Used correct type: PaymentResult not dict)
```

### Friday Reflection (Part of Your Weekly Reflection)

**During Friday 10:00 AM reflection:**

1. Look at daily-questions.txt for the week
2. Which QUICK CLARIFICATIONS turned into insights?
3. Which DEEP DIVES did you answer in walkthroughs?
4. What patterns emerged?
5. Add to your learning log: "This week I learned X"

---

## Why This System Works

**It captures without losing focus**
- You write it down, it's safe
- You keep working on your task
- No mental overhead of "remember this later"

**It structures your learning**
- Blockers get solved immediately (you're blocked anyway)
- Quick clarifications get answered today (low effort)
- Deep dives become tomorrow's walkthrough (high leverage)

**It prevents thrashing**
- You don't bounce between 10 half-answered questions
- You focus on one thing at a time
- Questions get answered deliberately, not randomly

**It compounds**
- After week 1: You've asked 20 questions, answered 20 questions
- Your mental model is 20 better
- Next time you see a similar pattern, you recognize it
- You stop asking the same question twice

---

## Your Question as an Example

**Your thought:** "How do I trace a function upstream?"

**My response:** This is a Type 3. Don't try to answer it right now while you're in the middle of code.

**What to do:**
1. Add to daily-questions.txt: "DEEP DIVE: How do I trace functions upstream? (Entry points, call chain discovery)"
2. Tomorrow or next day, make this your walkthrough topic
3. Pick a real function from your codebase
4. Use "Find References" to trace it upward
5. Write down the call chain
6. That's your answer (and your walkthrough is done)

**Result:** You've learned a technique + completed your walkthrough + answered your question

---

## Files You Need

### daily-questions.txt (Create this today)

```
=== DAILY QUESTIONS LOG ===

TEMPLATE:
Date: YYYY-MM-DD
Question type: QUICK / DEEP / BLOCKER
Question: [your question]
Answered: Y/N
Answer/Notes: [if answered, what's the answer?]

---

=== MONDAY, MAY 22 ===

Type: DEEP
Q: How do I trace functions upstream to find entry points?
A: N (Will answer in walkthrough)

Type: QUICK
Q: Why does OrderRepository return None vs throwing?
A: Y - Both patterns used in codebase, no strict rule

Type: QUICK
Q: Naming convention for private methods?
A: Y - Start with _ (checked style guide)

Type: BLOCKER
Q: Why is my mock failing?
A: Y - Was passing dict instead of PaymentResult object

---

=== TUESDAY, MAY 23 ===

[And so on...]
```

Keep it simple. Plain text. Update it daily.

---

## Summary

| Question Type | When | How to Answer | Time |
|---|---|---|---|
| **BLOCKER** | During work | Stop, solve now (Google, team, Claude) | 5–15 min |
| **QUICK** | End of day | Quick lookup or question | 5 min each |
| **DEEP** | Use as walkthrough | Read code, trace flows, explore | 30 min |

**Your question today** ("How do I trace upstream?") is a DEEP dive. 

**What to do:** Write it down. Use it as your next walkthrough. Pick a function, trace upward, write down the call chain. That's your answer. Boom, walkthrough complete + question answered.

---

That's it. Simple system. Captures, organizes, answers deliberately.

By the end of week 1, you'll have 20+ questions captured and answered. You'll see patterns. You'll know your codebase better. You'll stop asking the same question twice.

Make sense?
