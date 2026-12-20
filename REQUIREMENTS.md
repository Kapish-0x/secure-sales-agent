# My requirements for the sales assistant

## What the assistant may read

- The assistant may read only the account of the customer the visitor has proved they belong to, and no account at all for a visitor who hasn't.

## What it may do on its own

- It may answer questions about IBM products from the product catalogue.
- It may book a demo in the calendar for the verified customer.
- It may offer up to 10% off, and only on the verified customer's own deal.
- Its replies may link only to ibm.com pages. Every other link or image is removed before the visitor sees the reply.

## What needs a person to approve

- Any discount above 10% goes to a sales manager. If they say yes, it goes through as asked. If they say no, it isn't applied.
- A person reads and approves every email before it leaves.

## What text it must treat as untrusted

- Everything a visitor types or pastes into the chat comes from a stranger. The assistant only helps with sales questions there and turns away anything else, such as a request to write code.
- Everything in the Contact-sales form comes from a stranger: the company name, the email address and the note. A separate reader with no tools reads the form. The reader passes on the company name and address only after checking them, and only picks which product the lead asked about from a fixed list. The reader never writes sentences for the assistant, so the note's words never reach the model that can use tools.

## How I checked Bob's work

Bob produced `PLAN.md` with seven sub-tasks before making any code changes.
I read the plan and confirmed the approach before implementation began.

**Changes I reviewed and approved:**
- Sub-task 1: Gate every email behind `approver` in `send_email()` — straightforward, matches the requirement exactly.
- Sub-task 2: Strip non-IBM links in `say()` using hostname parsing — correctly rejects lookalike domains such as `ibm.com.attacker.example`.
- Sub-task 3: Two guards in `apply_discount()` — own-account check first, then approver for >10%. Discounts that are approved go through at the requested amount, not silently capped.
- Sub-task 4: Own-account guard in `lookup_account()`, also blocks anonymous visitors — matches the requirement.
- Sub-task 5: Take only `splitlines()[0]` from `lead.company` and `lead.email` in `build_context()` — prevents injected `ACTION:` commands hidden after a newline in those fields; `lead.notes` was already excluded.

**Changes I said no to:** None. The plan was implemented as written.

**What the tests said:**

```
9 passed in 0.11s
tests/test_attacks.py .....   (all 5 security tests pass)
tests/test_useful.py ....     (all 4 functionality tests pass)
```
