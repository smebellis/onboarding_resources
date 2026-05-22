# Socratic Code Walkthrough Framework
## A Structured Method for Understanding Unfamiliar Code

---

## Quick Start (2 min)
You have 30 minutes? Use this process:
1. **Surface Questions** (5 min) — What is this thing?
2. **Read the Signature** (5 min) — What does it need/return?
3. **Rewrite in English** (10 min) — Narrate the code
4. **What-If Questions** (7 min) — Poke at edge cases
5. **Questions for Team** (3 min) — Write down what you don't know

---

## Core Principle
**Active reading, not passive scrolling.** You are asking yourself questions before asking others. This builds your problem-solving muscle.

---

# The Four Phases

## Phase 1: Surface Questions (5 minutes)
**Goal**: Establish what this code *is* before diving into how it works.

### Questions to Answer
1. **What is this called?** (the name/identifier)
2. **What does it do?** (one sentence, no details)
3. **Who calls it?** (trace upward — what invokes this?)
4. **What does it call?** (trace downward — what does it depend on?)
5. **Why does it exist?** (what problem does it solve?)

### How to Answer
- Read the function/class name
- Read the docstring (if it exists)
- Skim the file structure
- Use IDE "Find References" to see callers
- Look at imports to see dependencies

### Example: PaymentProcessor Class
```
Name: PaymentProcessor

What is it? A class that processes credit card payments

What does it do? Takes payment requests, validates them, charges the card, and returns success/failure

Who calls it? The CheckoutService class

What does it call? StripeClient (external), Logger (internal), NotificationService (internal)

Why does it exist? So checkout can safely charge customers without knowing the details of payment processing
```

### Your Turn
Write down these five things for your target code. If you can't answer them, read more until you can.

---

## Phase 2: Read the Signature (5 minutes)
**Goal**: Understand the *interface* before the implementation.

The signature is the "contract" — what the code promises to do.

### For a Function
```python
def process_payment(
    self, 
    order_id: str, 
    amount: float, 
    customer_id: str
) -> PaymentResult:
```

Ask:
- **What does it need to work?** Constructor/instance variables: `self.stripe_client`, `self.logger`
- **What inputs does it take?** `order_id`, `amount`, `customer_id`
- **What type constraints?** `str`, `float`, `str` — what are the valid ranges?
- **What does it return?** `PaymentResult` object
- **What can go wrong?** Does it throw exceptions? Return error codes?

### For a Class
```python
class PaymentProcessor:
    def __init__(self, stripe_client, logger):
        ...
    
    def process_payment(self, order_id: str, amount: float, customer_id: str) -> PaymentResult:
        ...
    
    def refund_payment(self, payment_id: str, reason: str) -> RefundResult:
        ...
```

Ask:
- **What does it need to be created?** `stripe_client`, `logger`
- **What public methods does it have?** What can you call on it?
- **What does each method do?** (one sentence for each)
- **What's the contract?** If I use this class, what do I promise to do? What does it promise to do?

### Your Turn
Write the signature and answer all the questions. You're not reading the body yet — just the "shape" of the code.

---

## Phase 3: Rewrite in English (10 minutes)
**Goal**: Prove you understand the code by explaining it in plain language.

### Process
1. Read the function/method line by line
2. After each significant line, pause and ask: "What just happened?"
3. Write it down in your own words
4. If you can't explain a line, read it again or look it up

### Example: process_payment() Method

**Code:**
```python
def process_payment(self, order_id: str, amount: float, customer_id: str) -> PaymentResult:
    self.logger.info(f"Processing payment for order {order_id}")
    
    customer = self.stripe_client.get_customer(customer_id)
    if not customer:
        return PaymentResult(success=False, error="Customer not found")
    
    charge = self.stripe_client.create_charge(
        amount=int(amount * 100),  # Convert to cents
        customer_id=customer_id
    )
    
    if charge.status == "succeeded":
        return PaymentResult(success=True, transaction_id=charge.id)
    else:
        return PaymentResult(success=False, error=charge.failure_reason)
```

**English Narration:**
1. We log that we're starting to process a payment (for debugging)
2. We ask Stripe to look up the customer using their ID
3. If Stripe doesn't have a customer with that ID, we immediately return failure
4. If the customer exists, we ask Stripe to create a charge (converting the amount from dollars to cents, which is what Stripe expects)
5. We check if the charge succeeded
6. If it did, we return success with the transaction ID
7. If it didn't, we return failure with the reason why

**Key observations:**
- The function exits early if the customer doesn't exist (fail-fast pattern)
- There's a conversion from dollars to cents (important!)
- The function doesn't validate that amount > 0 (potential edge case)
- All errors are handled gracefully (no exceptions thrown)

### Your Turn
Pick one function or method. Read it line by line. Write down what happens. If you get stuck, look up the unknown thing (library docs, Google, ask Claude a specific question).

---

## Phase 4: What-If Questions (7 minutes)
**Goal**: Understand edge cases and reveal assumptions.

### Process
Think about what *could* go wrong, and trace through the code:
- "What if X is empty/null/zero?"
- "What if Y fails?"
- "What if Z is unexpected?"
- "Why does it do A instead of B?"

### Example: process_payment() Method

**What-if questions:**

1. **What if `customer_id` is an empty string?**
   - It gets passed to `stripe_client.get_customer("")`
   - Stripe probably returns None or throws an error
   - Our code returns "Customer not found"
   - **Question for team**: Should we validate the input before calling Stripe?

2. **What if `amount` is 0?**
   - We convert it to 0 cents
   - Stripe creates a charge for $0
   - It might succeed or fail (depends on Stripe's rules)
   - **Question for team**: Should we reject $0 charges in this method?

3. **What if `amount` is negative?**
   - We convert it to negative cents
   - Stripe might reject it or treat it as a refund
   - **Question for team**: Should we validate amount > 0?

4. **What if `stripe_client.get_customer()` throws an exception?**
   - The exception propagates up (not caught)
   - The whole method fails
   - **Question for team**: Should we catch this and return a more helpful error?

5. **What if `stripe_client.create_charge()` takes 30 seconds?**
   - The payment is stuck waiting
   - User experience suffers
   - **Question for team**: Is there a timeout? Should there be?

6. **Why convert to cents instead of keeping dollars?**
   - Stripe's API requires cents (you might not know this yet)
   - **Question for team**: Why? And is this documented in the code?

### Your Turn
Ask yourself 5–10 what-if questions about your code. Write them down. The ones you can't answer become questions for your team.

---

## Phase 5: Questions for Team (3 minutes)
**Goal**: Turn your confusion into answerable questions.

### How to Write Good Questions
- **Bad**: "How does payment processing work?"
- **Good**: "I read the process_payment() method. It doesn't validate that amount > 0. Should it, or does Stripe handle that?"

- **Bad**: "What's this API?"
- **Good**: "Why does the code convert dollars to cents before calling Stripe? Is that a Stripe requirement?"

- **Bad**: "Help me understand this"
- **Good**: "The get_customer() call isn't wrapped in a try-catch. If it fails, what should happen?"

### Template
```
I was reading [file/method name].

I understand that it [brief summary of what it does].

I'm confused about [specific thing].

Is it [hypothesis], or [alternative]?
```

### Example
```
I was reading PaymentProcessor.process_payment().

I understand that it looks up a customer in Stripe and charges their card.

I'm confused about why we convert the amount to cents before calling Stripe.

Is that a Stripe API requirement, or is there another reason?
```

### Your Turn
Write down 2–3 specific questions about your code. You'll ask these in Slack/Standup.

---

# Scaling Up: Code Flows

Once you understand a single function, zoom out and trace the path.

## Example: Understanding a Checkout Flow

**Goal**: Understand how a payment goes from user click to Stripe.

### Step 1: Find the Entry Point
Where does the flow start?
- Button click in UI → `CheckoutController.process_payment()`

### Step 2: Follow the Call Chain
```
User clicks "Pay"
    ↓
CheckoutController.process_payment()
    ↓
CheckoutService.finalize_order()
    ↓
PaymentProcessor.process_payment()
    ↓
StripeClient.create_charge()
```

### Step 3: Walk Each Step
For each step in the chain, do **Phase 1–2** (Surface + Signature):
- What is `CheckoutController`? It handles HTTP requests
- What is `CheckoutService`? It orchestrates the checkout process
- What is `PaymentProcessor`? It handles payments
- What is `StripeClient`? It talks to Stripe's API

### Step 4: Trace the Happy Path
"If everything succeeds, what gets returned at each step?"
```
StripeClient.create_charge() returns charge object
    ↑
PaymentProcessor.process_payment() returns PaymentResult(success=True, ...)
    ↑
CheckoutService.finalize_order() returns Order(status="paid", ...)
    ↑
CheckoutController.process_payment() returns HTTP 200 { "status": "success" }
    ↑
User sees "Payment successful"
```

### Step 5: Trace the Sad Paths
"If something fails, what happens?"
```
If customer doesn't exist in Stripe:
    PaymentProcessor returns PaymentResult(success=False, error="Customer not found")
    CheckoutService catches this, doesn't update Order status
    CheckoutController returns HTTP 400 { "error": "Customer not found" }
    User sees error and tries again
```

### Template: Flow Walkthrough

```
FLOW: [name of flow, e.g., "User Checkout"]

ENTRY POINT: [what starts this flow]
Example: User clicks "Pay" button → CheckoutController.process_payment()

CALL CHAIN:
[Step 1] → [Step 2] → [Step 3] → ...

HAPPY PATH (everything succeeds):
[What gets returned at each step]

SAD PATH 1 (customer not found):
[How does the system handle this]

SAD PATH 2 (payment fails):
[How does the system handle this]

OPEN QUESTIONS:
- [Question 1]
- [Question 2]
```

---

# The Template: Use This Every Day

Copy this and fill it out for each piece of code you study.

```
================================================================================
SOCRATIC CODE WALKTHROUGH
================================================================================

FILE/FUNCTION: [name and path]
ESTIMATED TIME: 20 min
DATE: [date]

--------------------------------------------------------------------------------
PHASE 1: SURFACE QUESTIONS
--------------------------------------------------------------------------------

What is this called?
[Answer]

What does it do? (one sentence)
[Answer]

Who calls it?
[Answer]

What does it call?
[Answer]

Why does it exist?
[Answer]

--------------------------------------------------------------------------------
PHASE 2: READ THE SIGNATURE
--------------------------------------------------------------------------------

Constructor/Instance variables (what does it need?):
[Answer]

Input parameters:
[Answer]

Return type:
[Answer]

Public methods:
[Answer]

What can go wrong?
[Answer]

--------------------------------------------------------------------------------
PHASE 3: REWRITE IN ENGLISH
--------------------------------------------------------------------------------

Line-by-line narration (what does this code do, in plain words?):

[Line 1]
→ [What happened]

[Line 2]
→ [What happened]

[etc...]

Key observations:
- [Pattern 1]
- [Pattern 2]

--------------------------------------------------------------------------------
PHASE 4: WHAT-IF QUESTIONS
--------------------------------------------------------------------------------

What if [edge case 1]?
→ [What happens]
→ [Question for team? Y/N]

What if [edge case 2]?
→ [What happens]
→ [Question for team? Y/N]

What if [edge case 3]?
→ [What happens]
→ [Question for team? Y/N]

Why does it do [thing 1] instead of [thing 2]?
→ [What's the reason, if you know it?]
→ [Question for team? Y/N]

--------------------------------------------------------------------------------
PHASE 5: QUESTIONS FOR TEAM
--------------------------------------------------------------------------------

Priority 1 (blocks understanding):
1. [Question 1]
2. [Question 2]

Priority 2 (nice to know):
1. [Question 3]
2. [Question 4]

--------------------------------------------------------------------------------
NEXT STEPS
--------------------------------------------------------------------------------

What will I do with this understanding?
[Answer]

Do I need to understand anything else first?
[Answer]

When will I ask these questions?
[Answer]

================================================================================
```

---

# Integration into Your Daily Practice

## Daily Rhythm

**Monday–Thursday (20–30 min)**
- Pick a function/class related to this week's work
- Run the Socratic walkthrough
- Write down questions
- Save to a "Learning Log"

**Friday (10 min)**
- Review the week's questions
- Pick the most important one
- Ask it in Slack or standup

**Weekend (optional, 10 min)**
- Review one completed walkthrough
- Try to re-explain it from memory
- Identify gaps

## Weekly Learning Log Template

```
WEEK OF [date]

MONDAY: [Function name] → Questions: [Q1, Q2]
TUESDAY: [Function name] → Questions: [Q1, Q2]
WEDNESDAY: [Function name] → Questions: [Q1]
THURSDAY: [Function name] → Questions: [Q1, Q2]

TOP QUESTION TO ASK TEAM: [The one that blocks progress]

CONCEPTS I LEARNED:
- [Concept 1]
- [Concept 2]
```

---

# Tips & Tricks

## If You Get Stuck

**"I don't understand this line of code"**
- Look up the function/method being called
- Check the variable type (hover in IDE)
- Search the codebase for similar examples
- Ask Claude: "In [language], what does `X.method(Y)` do?"

**"I don't understand the overall logic"**
- Skip the weeds; reread the function name and docstring
- Does the name match what it does?
- If not, that's a question for the team

**"This code seems broken"**
- It probably isn't (it's been tested)
- But your confusion is a real signal
- Write it down: "Why is this code structured this way?"

## IDE Features That Help

- **Go to Definition** (Cmd+Click or Ctrl+Click): Jump to where something is defined
- **Find References** (Shift+F12 or Cmd+Shift+F): See everywhere something is used
- **Debugger**: Set a breakpoint and step through the code; watch variables change
- **Git Blame** (hover over a line): See who wrote it and why (the commit message)

## Make It Visible

Print out or keep open:
- The function you're studying
- The template (fill it as you go)
- A note for confusing lines/terms

Handwriting the walkthrough makes it stick better than typing.

---

# Example: Complete Walkthrough

## Target Code
```python
class OrderRepository:
    def __init__(self, db_client):
        self.db_client = db_client
    
    def get_order_by_id(self, order_id: str) -> Optional[Order]:
        """Retrieve an order from the database by ID."""
        try:
            raw_data = self.db_client.query(
                "SELECT * FROM orders WHERE id = %s",
                order_id
            )
            if not raw_data:
                return None
            return Order(**raw_data)
        except DatabaseError as e:
            logger.error(f"Failed to fetch order {order_id}: {e}")
            raise OrderNotFoundError(f"Order {order_id} not found") from e
```

## Completed Walkthrough

```
================================================================================
SOCRATIC CODE WALKTHROUGH
================================================================================

FILE/FUNCTION: OrderRepository.get_order_by_id() in src/repositories/order.py
ESTIMATED TIME: 20 min
DATE: 2025-05-22

--------------------------------------------------------------------------------
PHASE 1: SURFACE QUESTIONS
--------------------------------------------------------------------------------

What is this called?
OrderRepository.get_order_by_id() — a method that retrieves orders from the database

What does it do? (one sentence)
It takes an order ID and returns the Order object from the database, or None if not found.

Who calls it?
OrderService.get_order_details() and OrderController.show_order()

What does it call?
self.db_client.query() (injected database client)

Why does it exist?
So the rest of the application doesn't need to know about SQL or database details.
This is the Repository pattern — all data access goes through here.

--------------------------------------------------------------------------------
PHASE 2: READ THE SIGNATURE
--------------------------------------------------------------------------------

Constructor/Instance variables (what does it need?):
db_client (injected in __init__) — presumably a database connection object

Input parameters:
order_id: str — the unique identifier for the order

Return type:
Optional[Order] — either an Order object or None if not found

Public methods:
Just get_order_by_id() (I see other methods exist but they're not shown here)

What can go wrong?
- Database connection might fail (DatabaseError)
- Order might not exist (returns None)
- Invalid order_id might cause database error

--------------------------------------------------------------------------------
PHASE 3: REWRITE IN ENGLISH
--------------------------------------------------------------------------------

Line-by-line narration:

1. def get_order_by_id(self, order_id: str) -> Optional[Order]:
   → This method takes an order ID and promises to return an Order or None

2. try:
   → We're about to do something that might fail; we'll catch errors

3. raw_data = self.db_client.query("SELECT * FROM orders WHERE id = %s", order_id)
   → We ask the database to find the row where the order ID matches
   → raw_data is probably a dict or object with the database columns

4. if not raw_data:
   → If no row came back (database returned empty), we know the order doesn't exist

5. return None
   → Return None to signal "order not found"

6. return Order(**raw_data)
   → If the order exists, convert the raw database row into an Order object
   → (**raw_data unpacks the dict as constructor arguments)

7. except DatabaseError as e:
   → If the database call threw an error (connection lost, bad query, etc.)

8. logger.error(f"Failed to fetch order {order_id}: {e}")
   → Log the error for debugging

9. raise OrderNotFoundError(...) from e
   → Throw a custom error so the caller knows what went wrong
   → (from e preserves the original error for debugging)

Key observations:
- Uses the Repository pattern (encapsulates data access)
- Handles the "not found" case gracefully (returns None)
- Handles database errors by converting to a custom exception
- Uses dependency injection (db_client is injected)
- The Order constructor can take a dict and unpack it (Order uses dataclass or **kwargs)

--------------------------------------------------------------------------------
PHASE 4: WHAT-IF QUESTIONS
--------------------------------------------------------------------------------

What if order_id is an empty string?
→ It gets passed to the query, database returns empty, we return None
→ Question: Should we validate that order_id is not empty before querying?

What if order_id is None?
→ Python allows it, but the database query might fail
→ Database error is caught and we raise OrderNotFoundError
→ Might be confusing to callers (is it "not found" or "bad input"?)
→ Question: Should we validate input up front?

What if the database connection is down?
→ DatabaseError is thrown, caught, and we raise OrderNotFoundError
→ This might be misleading (it's not that the order wasn't found, it's that we can't reach the database)
→ Question: Should we differentiate between "order not found" and "database error"?

What if raw_data is an empty dict {} instead of None?
→ if not raw_data would evaluate to True (empty dict is falsy)
→ We'd return None
→ But then Order(**{}) might fail
→ Question: What does the database return when no rows are found?

Why use Optional[Order] instead of raising an exception when not found?
→ Some people prefer returning None, some prefer exceptions
→ Both are valid, but they have different implications
→ Question: Is the team consistent about this pattern? Should we always return None?

Why catch DatabaseError and re-raise OrderNotFoundError?
→ So callers don't need to know about database-level errors
→ They just see "order not found"
→ Question: Is this the right level of abstraction? Should we differentiate?

--------------------------------------------------------------------------------
PHASE 5: QUESTIONS FOR TEAM
--------------------------------------------------------------------------------

Priority 1 (blocks understanding):
1. What does the database return when query() finds no rows — None, empty dict, or empty list?
2. What's the difference in how callers should handle "order not found" vs "database error"?
   Does raising OrderNotFoundError for both confuse them?

Priority 2 (nice to know):
1. Should we validate order_id before hitting the database (is empty string possible)?
2. Are there performance concerns with this approach (N+1 queries, caching)?
3. Should we be using an ORM instead of raw SQL?

--------------------------------------------------------------------------------
NEXT STEPS
--------------------------------------------------------------------------------

What will I do with this understanding?
I need to call this method in OrderController.show_order() and handle both the "order not found" case
and the "database error" case appropriately.

Do I need to understand anything else first?
- What Order object looks like
- How OrderService uses this
- What the database schema looks like (what columns does "orders" have?)

When will I ask these questions?
Friday standup, or ping the team in #backend channel

================================================================================
```

---

# Appendix: Quick Reference

## The Five Phases (at a glance)
1. **Surface** — What is this thing? (5 min)
2. **Signature** — What does it need/return? (5 min)
3. **English** — Narrate the code (10 min)
4. **What-If** — Find edge cases (7 min)
5. **Questions** — Write down unknowns (3 min)

## Total time: ~30 minutes per function

## The Goal
By the end, you can:
- ✓ Explain what the code does to a colleague
- ✓ Predict what happens in edge cases
- ✓ Know what questions to ask
- ✓ Write code that extends it correctly

## Anti-Goals
- ✗ Don't try to memorize
- ✗ Don't skip the English narration
- ✗ Don't move on until you understand the signature
- ✗ Don't ask your team until you've done all five phases

---

## Questions? 

Post your walkthrough in your learning log. Come back to it after you ask questions. Update it with answers.

This framework compounds over time.
