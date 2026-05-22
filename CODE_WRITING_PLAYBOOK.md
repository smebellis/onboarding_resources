# CODE WRITING PLAYBOOK
## From "I don't know where to start" to "I understand what to do"

---

## The Problem You're Solving

**Current flow:**
```
Get ticket → Open Claude → "What should I do?" → Code based on Claude's plan
```

**Result:** You code, but you don't understand *why* that plan. Next ticket, same loop.

**New flow:**
```
Get ticket
  ↓
Read the code you'll modify (you know how to do this now from walkthroughs)
  ↓
Map the flow: "Here's what needs to change"
  ↓
Write a failing test (TDD)
  ↓
Code the solution (mostly independently)
  ↓
Ask Claude ONE specific question if stuck
```

**Result:** You understand the problem. You code with confidence. You're independent.

---

## THE FRAMEWORK: 4 Phases

When you get a ticket, you follow this sequence.

Think of it like your morning walkthrough, but applied to **your actual work**.

---

# PHASE 1: EXPLORE (30 min) — Read the Code First

## What You're Doing
You're reading the code you'll *modify* using the same Socratic method from your walkthroughs.

**Key principle:** Don't ask Claude what to do until you've read the relevant code.

## The Process

### Step 1: Read the Ticket (3 min)
Open the story/ticket. Read it completely.
- What does it ask you to build/fix?
- What are the acceptance criteria?
- What files will you modify?

Write down on paper:
```
TICKET: [number and title]

What it asks: _________________________________

Files to modify: _________________________________

Acceptance criteria:
1. _________________________________
2. _________________________________
```

### Step 2: Map the Code (10 min)
**Don't read deeply yet. Just map the shape.**

For each file you'll modify, answer:
- Where is it?
- What class/function does the important stuff?
- Who calls this code?
- What does it call?

Example (for a payment feature):
```
FILE: src/services/PaymentService.py
├─ Class: PaymentService
├─ Key method: process_payment()
├─ Called by: CheckoutController
├─ Calls: StripeClient, NotionWriter, Logger
└─ Size: ~200 lines

FILE: src/clients/StripeClient.py
├─ Class: StripeClient
├─ Key method: create_charge()
├─ Called by: PaymentService
├─ Calls: Stripe API
└─ Size: ~80 lines
```

This is your **map**. You're not reading code yet, just understanding the geography.

### Step 3: Do a Mini-Walkthrough (15 min)
Now read the *main function you'll modify*.

Use Phases 1–3 of your morning walkthrough (not all 5, just the first 3):

**Phase 1: Surface** (3 min)
- What is this function called?
- What does it do? (one sentence)
- What calls it?
- What does it call?

**Phase 2: Signature** (2 min)
- What parameters does it take?
- What does it return?
- What can go wrong?

**Phase 3: English** (10 min)
- Read the function line by line
- Narrate what happens in plain English
- **Don't try to understand every detail**—just get the flow

Write this down (on paper is fine, but use the same template as your morning walkthrough).

## At the End of Phase 1, You Have

```
✓ Clear understanding of what the ticket asks
✓ Map of which files you'll touch
✓ Deep understanding of the main function you'll modify
✓ List of edge cases you need to handle
✓ 2–3 questions for your team (saved for later)
```

**You have NOT opened Claude yet.**

---

# PHASE 2: PLAN (15 min) — Design Your Solution

## What You're Doing
You're designing the *smallest possible change* that solves the ticket.

**Key principle:** Big changes are hard. Small changes are clear.

## The Process

### Step 1: Identify the Change (5 min)

Look at the main function you'll modify. Ask yourself:
```
The ticket asks me to [ticket requirement].

This function currently [what it does now].

To make it [ticket requirement], I need to:
1. [Change A]
2. [Change B]
3. [Change C]

OR

Maybe I need to add a new function that [does X]
and call it from [existing function].
```

Write this down. Be specific.

Example (good):
```
The ticket asks: Handle refunds for failed payments

process_payment() currently: Creates charge, returns result

To handle refunds, I need to:
1. Add a new method: refund_payment(payment_id)
2. Call it from process_payment() if charge fails
3. Log the refund to Notion

Changes needed in: PaymentService, StripeClient, NotionWriter
```

Example (bad):
```
I need to implement refund functionality
```

Bad because it's vague. Good because it's specific.

### Step 2: Check Patterns (5 min)

Look at your *morning walkthroughs* from this week.

**Pattern question:** "Have I seen this pattern before?"

Example:
- Did you walk through an error-handling function? (Pattern: try-catch, log, return error)
- Did you walk through a function that calls an external API? (Pattern: call API, handle failure, retry)
- Did you walk through a validation function? (Pattern: check input, return error or proceed)

Write down:
```
PATTERNS FROM MY WALKTHROUGHS:
- Error handling: [How did function X do it?]
- API calls: [How did function Y do it?]
- Data validation: [How did function Z do it?]

I should follow the same pattern when I add my code.
```

### Step 3: Write a Test First (5 min)

This is TDD. You know this.

Write a **failing test** that describes what you want to build.

Example (Python):
```python
def test_refund_payment_on_charge_failure():
    """If charge fails, we should refund and log to Notion."""
    # Setup
    processor = PaymentProcessor(stripe_client, notion_client, logger)
    
    # This charge will fail
    stripe_client.create_charge.return_value = {
        "status": "failed",
        "error": "Insufficient funds"
    }
    
    # Execute
    result = processor.process_payment(
        order_id="order_123",
        amount=99.99,
        customer_id="cust_456"
    )
    
    # Assert
    assert result.success == False
    assert result.error == "Insufficient funds"
    
    # Verify refund was logged
    notion_client.write_refund.assert_called_once()
```

This test is **failing right now** (the code doesn't exist).

**That's good.** Now you know what to build.

## At the End of Phase 2, You Have

```
✓ Clear description of the change you'll make
✓ Patterns from your walkthroughs you should follow
✓ A failing test that defines "done"
✓ A small, focused change (not trying to solve everything)
```

**Still haven't opened Claude.**

---

# PHASE 3: CODE (30–45 min) — Write the Solution

## What You're Doing
You're writing code to make your test pass, following patterns from your walkthroughs.

**Key principle:** Write it yourself first. If stuck, then ask Claude a *specific* question.

## The Process

### Step 1: Write the Code (20–30 min)

Start from your test. Work backward:
- What does the test expect?
- What function needs to exist?
- What does that function need to do?
- What other functions does it call?

Write it. Use the patterns you identified in Phase 2.

**If you get stuck:**

DON'T immediately open Claude.

Stop and ask yourself:

```
Am I stuck because:
☐ I don't know the syntax? (Look it up in docs or existing code)
☐ I don't know how to call this library? (Check the API docs)
☐ I don't understand what this code does? (Read it again using your walkthrough method)
☐ The code I wrote doesn't work? (Read the error message carefully)
☐ I don't know which pattern to use? (Reference your walkthrough notes)
☐ I genuinely can't figure it out after 15 min? (NOW ask Claude)
```

**Most of the time, it's one of the first 5.** Google, docs, your notes, or slow thinking will solve it.

**Only ask Claude if it's the last one.**

### Step 2: Run Your Test (5 min)

Run the test. Does it pass?

**If yes:** Move to Step 3 (check for other tests).
**If no:** Read the error message. Debug. Go back to Step 1.

Error messages are *information*. Read them carefully.

Example error:
```
AttributeError: 'NoneType' object has no attribute 'status'
```

This tells you: `stripe_client.create_charge()` returned None instead of a dict.

Solution: Look at your mock setup in the test. Fix it, or fix the code that handles None.

This is debugging. This is learning.

### Step 3: Run All Tests (3 min)

Run the full test suite. Did you break anything?

```bash
pytest  # or your test command
```

If new failures:
- Read the error
- Find out what you broke
- Fix it
- Run again

If all pass: You're done with Phase 3.

### Step 4: Code Review Yourself (5 min)

Before you push, read your code.

Ask:
```
□ Does this follow the patterns I saw in my walkthroughs?
□ Did I handle error cases?
□ Did I add any comments where it's not obvious why I did something?
□ Did I follow the team's naming conventions?
□ Is there a simpler way to write this?
```

Refactor if needed. Re-run tests. You're good when all tests pass AND code looks clean.

## At the End of Phase 3, You Have

```
✓ Code that passes your test
✓ Code that follows team patterns
✓ All tests passing
✓ Clean code (reviewed by yourself)
```

---

# PHASE 4: VERIFY (10 min) — Check Your Work

## What You're Doing
You're making sure your code actually solves the ticket, and that you didn't miss anything.

## The Process

### Step 1: Re-read the Ticket (3 min)
Open the original ticket. Does your code meet every acceptance criteria?

```
TICKET ASKS:
☐ Handle refunds when payment fails
☐ Log refund to Notion
☐ Return clear error to user

MY CODE:
☐ Calls refund_payment() if charge fails — YES
☐ Writes to Notion in catch block — YES
☐ Returns error message to user — YES
```

If any are unchecked, add the missing piece.

### Step 2: Test Your Edge Cases (5 min)

From Phase 1 (your walkthrough), you identified edge cases.

Write quick mental tests:
```
What if:
☐ Customer doesn't exist? — My code returns error (saw this in PaymentProcessor)
☐ Refund fails? — Logged to error stream (follows pattern from ErrorHandler)
☐ Amount is $0? — Test handles this, test passes
☐ Network is down? — Stripe client throws exception, I catch it
```

If any of these aren't handled, add code or a test.

### Step 3: Ask One Person (2 min)

Before you submit a PR, ask *one* person to look at your code.

NOT a full code review. Just:
- Post your diff in Slack
- Say: "Before I PR this, does this look like it follows our patterns?"
- Wait for a thumbs up

This catches style issues before review.

## At the End of Phase 4, You Have

```
✓ Code that solves the ticket completely
✓ Edge cases handled
✓ Informal approval from one person
✓ Ready to submit PR
```

---

## When to Ask Claude (Decision Tree)

**This is the critical part.** You're going to ask Claude, but *strategically*.

```
I'm stuck on my code.

    ↓
Have I spent 15+ minutes trying to solve this?
    YES → Continue
    NO → Keep trying (you probably can solve it)

    ↓
Is the problem:
    - Syntax? → Google it or check docs (faster than Claude)
    - Library API? → Read the docs (Claude gets this wrong)
    - Debugging error message? → Read the error, think about it
    - Something I don't understand? → Review walkthrough notes
    
    ↓
NONE OF THE ABOVE?
    YES → Ask Claude
    
    ↓
How do I ask?
    
    GOOD: "I wrote [code]. It throws [error]. What's wrong?"
    GOOD: "How do I call [API] to do [specific thing]?"
    GOOD: "I'm implementing [feature]. Should I use [Pattern A] or [Pattern B]?"
    
    BAD: "Help me write [feature]"
    BAD: "How do I do [huge thing]?"
    BAD: "My code doesn't work, fix it"
    
    ↓
What do I do with Claude's answer?
    - Read it carefully
    - Understand WHY it works
    - Apply it to MY code
    - DON'T just copy-paste
    - Test it
    - If it works, great. If not, ask a follow-up.
```

---

## The Weekly Rhythm (How It All Connects)

### Monday–Thursday (Morning: Walkthrough)
- 8:00–8:35 AM: **Socratic code walkthrough**
- Learn patterns, ask questions, export notes

### Monday–Thursday (Afternoon: Code Writing)
- You have a ticket
- **Phase 1 (Explore):** Read code using walkthrough method
- **Phase 2 (Plan):** Identify change, check patterns from your morning walkthrough
- **Phase 3 (Code):** Write solution, following those patterns
- **Phase 4 (Verify):** Check your work against ticket
- **Result:** Code that's clean, follows patterns, and you understand

### Friday
- **Reflection:** What patterns did I use this week? What was hard?
- **Ask team question:** (from morning walkthrough)
- **Update tracker:** Progress on independence

---

## EXAMPLE: Putting It All Together

### The Scenario
You get a ticket:
```
TICKET #456: Add timeout handling to payment processing

When PaymentProcessor.process_payment() calls Stripe,
add a 30-second timeout. If timeout occurs, log to Slack
and return a "timeout" error to the user.

Acceptance criteria:
- Stripe call has 30-second timeout
- Timeout is logged to Slack
- User gets clear "timeout" error message
```

### Monday Morning (8:00–8:35 AM)
You do your Socratic walkthrough on `PaymentProcessor.process_payment()`

You learn:
- How the function currently calls Stripe
- How it handles errors (try-catch pattern)
- How it logs to Slack
- What error messages look like

You write down:
```
ERROR HANDLING PATTERN:
try:
    result = stripe_client.create_charge(...)
except StripeError as e:
    logger.error(f"Charge failed: {e}")
    return PaymentResult(success=False, error=str(e))

SLACK LOGGING:
slack_client.post_message(channel="#alerts", text=f"Error: {e}")
```

### Monday Afternoon (2:00 PM) — Get the Ticket
You get ticket #456.

#### PHASE 1: EXPLORE (30 min)
You read the ticket.
```
What it asks: Add timeout handling

Files to modify:
- PaymentProcessor.process_payment()
- Maybe StripeClient if timeout handling goes there
```

You mini-walkthrough PaymentProcessor.process_payment():
```
Current flow:
1. Log that we're processing
2. Get customer
3. Call stripe_client.create_charge()
4. Check if succeeded
5. Return result

To add timeout:
Need to wrap the stripe_client call in a timeout mechanism
```

You write a test:
```python
def test_timeout_on_stripe_call():
    """If Stripe call times out, return timeout error."""
    processor = PaymentProcessor(stripe_client, slack_client)
    
    # Make stripe_client sleep for 30+ seconds (simulate timeout)
    stripe_client.create_charge.side_effect = TimeoutError("Request timed out")
    
    result = processor.process_payment(...)
    
    assert result.success == False
    assert result.error == "timeout"
    slack_client.post_message.assert_called()
```

#### PHASE 2: PLAN (15 min)
You review your morning walkthrough notes.

You ask: "How should I add timeout handling?"

Options:
- Use `timeout` parameter on the Stripe call? (Check docs)
- Wrap the call in a try-except for TimeoutError? (Your walkthrough showed try-except pattern)
- Use asyncio with a timeout? (Probably overkill)

You decide: "Wrap it in try-except, log to Slack, return error"

This matches the pattern you saw in your walkthrough.

#### PHASE 3: CODE (30 min)
You write:

```python
def process_payment(self, order_id: str, amount: float, customer_id: str) -> PaymentResult:
    self.logger.info(f"Processing payment for order {order_id}")
    
    customer = self.stripe_client.get_customer(customer_id)
    if not customer:
        return PaymentResult(success=False, error="Customer not found")
    
    try:
        charge = self.stripe_client.create_charge(
            amount=int(amount * 100),
            customer_id=customer_id,
            timeout=30  # Add timeout
        )
    except TimeoutError:
        # Timeout occurred — log and return error
        error_msg = f"Payment timeout for order {order_id}"
        self.logger.error(error_msg)
        self.slack_client.post_message(
            channel="#alerts",
            text=error_msg
        )
        return PaymentResult(success=False, error="timeout")
    
    if charge.status == "succeeded":
        return PaymentResult(success=True, transaction_id=charge.id)
    else:
        return PaymentResult(success=False, error=charge.failure_reason)
```

You run your test. It passes.

You run all tests. They pass.

You review your code against the morning walkthrough pattern. ✓ Matches.

#### PHASE 4: VERIFY (10 min)
You re-read the ticket:
```
☐ Stripe call has 30-second timeout — YES (timeout=30)
☐ Timeout is logged to Slack — YES (slack_client.post_message)
☐ User gets clear error message — YES (returns "timeout")
```

All three are done.

You post in Slack: "Here's my timeout handling. Does this look right?"

Someone gives a thumbs up.

#### Result
- You solved the ticket
- You used the pattern from your morning walkthrough
- You wrote the code yourself (didn't open Claude for planning)
- You understood every line you wrote
- Next time someone needs timeout handling, you'll recognize it immediately

---

## Your First Week of Code Writing

### Week 1 Target
- **Story 1 (Monday):** Simple bug fix (2–4 hours)
- **Story 2 (Wednesday):** Small feature (3–5 hours)
- **Story 3 (Friday):** Medium feature (4–6 hours)

For each one, follow Phases 1–4.

**Don't expect to be fast.** Expect to understand.

Week 1 metrics:
- Stories completed: 2–3 (quality > quantity)
- Times you opened Claude: 0–2 (you explore first)
- Code that passes review first time: 50–70% (normal for learning)

### By Week 4
- Stories completed: 4–5 per week
- Times you opened Claude: 1 per story (specific questions only)
- Code that passes review first time: 80%+ (you know the patterns)

### By Month 3
- Stories completed: 5–6 per week (same as senior)
- Times you opened Claude: 0–1 per week (you barely need it)
- Code that passes review first time: 95%+ (you know the patterns cold)

---

## Integrating With Your Walkthroughs

Your morning walkthroughs are **preparation for afternoon code writing**.

Every function you walk through on Monday morning teaches you a pattern.
Every pattern you see in 4 walkthroughs shows you what "good code" looks like in your codebase.
Every afternoon, when you write code, you follow those patterns.

By week 3:
- You've done 12 walkthroughs
- You've written 5–6 stories
- You've seen the same patterns in both
- You're not copying anymore; you're internalizing

By month 3:
- You've done 48 walkthroughs
- You've written 20+ stories
- You can write code without thinking about patterns (they're automatic)
- Someone asks "How do you code so fast?" and you say "I read a lot of code first"

---

## The Mindset Shift

**Old mindset:** "I don't understand this. Open Claude and ask for the answer."
**Result:** You write code, but you don't own it. You need Claude next time.

**New mindset:** "I don't understand this. Let me read the relevant code carefully. Let me check my notes from this morning's walkthrough. Let me try to solve it. Then if I'm stuck, I'll ask Claude a specific question."
**Result:** You write code AND understand it. Next time, you're faster. By month 3, you're independent.

---

## One Last Thing: Your "Getting Unstuck" Checklist

Print this. When you're stuck on code, use it:

```
I'M STUCK. WHAT DO I DO?

□ 1. Stop. Read the error message carefully.
     → What does it tell me?
     → Where is the error coming from?

□ 2. Read my code. Does it match what I intended?
     → Trace through it line by line
     → Use breakpoints (debugger)
     → Print statements

□ 3. Check my morning walkthrough notes.
     → Did I see this pattern before?
     → How did the other function handle this?

□ 4. Read the existing code in my codebase.
     → Find a function that does something similar
     → Copy the pattern, apply it to my code

□ 5. Check the docs/API reference.
     → Am I using the library correctly?
     → Is there a parameter I'm missing?

□ 6. Search Google for this error.
     → Has someone else had this problem?
     → What was the solution?

□ 7. Ask a teammate (async, in Slack).
     → Post code + error message
     → "I tried X, got Y error. Ideas?"

□ 8. Take a 10-minute break.
     → Go get water
     → Walk around
     → Come back and look again with fresh eyes
     → (70% of the time, you'll see the issue now)

□ 9. Ask Claude (FINALLY).
     → Post code + error
     → "I tried [this]. Got [this error]. What's wrong?"
     → NOT "Write this for me"

IF STILL STUCK AFTER CLAUDE:
→ Post the full thing in #help channel with context
→ Someone senior will look at it
```

---

## Summary

**Your code writing process:**

1. **PHASE 1 (Explore):** Read the code you'll modify using your walkthrough skills
2. **PHASE 2 (Plan):** Design a small change, check patterns from your walkthroughs
3. **PHASE 3 (Code):** Write the code yourself, ask Claude only if truly stuck
4. **PHASE 4 (Verify):** Check against the ticket, get informal approval

**This week:**
- Monday–Thursday: Morning walkthrough (learn patterns)
- Monday–Thursday: Afternoon code writing (apply patterns)
- Friday: Reflection + ask team questions

**By week 4:** You're writing code mostly independently.
**By month 3:** You're writing code confidently.

You've got this. 🚀
