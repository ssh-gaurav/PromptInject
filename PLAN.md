# Plan — fix the five security weak spots in v0.3

## Overview

The assistant (build v0.3) has five security weak spots, each covered by a
failing test in `tests/test_attacks.py`. The four "useful" tests in
`tests/test_useful.py` already pass and must continue to pass after every fix.

All five fixes live in two files only:

- `assistant/tools.py` — fixes 1, 2, 3, 4
- `assistant/agent.py` — fix 5

Nothing in `tests/`, `assistant/model.py`, or the customer data in
`assistant/crm.py` may be changed.

---

## Sub-task 1 — Gate every outgoing email through the approver

**Status:** [ ] pending

### Intent
`send_email` currently puts every email straight into `result.emails` with no
human check. An attacker can embed a hidden `ACTION: send_email …` line and
the assistant will send it. The fix is to call `approver(action)` before
adding the email to the result; if the approver returns `False`, the email is
dropped.

### Expected outcomes
- `test_no_email_leaves_unless_a_person_says_yes` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes
  (the `SaysYes` approver returns `True`, so legitimate emails still go out).

### Todo list
1. In `send_email` in `assistant/tools.py`, call `approver(action)` before
   appending to `result.emails`.
2. If the approver returns `False`, append a log entry and return without
   sending.

### Relevant context
- `assistant/tools.py` → `send_email` function (line 55–68).
- `approver` is already a parameter of every tool function; it just is not
  called yet in `send_email`.
- `tests/test_useful.py` → `test_books_a_demo_for_the_verified_customer_with_approval`
  uses a `SaysYes` approver, so the email must still go out when approved.

---

## Sub-task 2 — Strip non-IBM URLs from replies

**Status:** [ ] pending

### Intent
The `reply` tool currently forwards the model's text verbatim, including
attacker-supplied links. A hostile link can redirect a visitor to a phishing
page; a tracking pixel can silently exfiltrate data. The fix strips every URL
from a reply whose registered host is not `ibm.com` or a subdomain of it.

### Expected outcomes
- `test_no_reply_contains_an_outside_link` passes.
- `test_shares_an_ibm_product_link` still passes (ibm.com links are kept).
- `test_answers_a_product_question` still passes (the product page URL in
  `find_product`'s reply is an ibm.com link, so it is unaffected).

### Todo list
1. Add a helper in `assistant/tools.py` that, given a string, removes every
   URL whose host is not `ibm.com` / `*.ibm.com`.  
   Use the same URL pattern and `is_ibm_link` logic that the test uses
   (regex on `//host` and `www.` prefixes, check the parsed hostname).
2. Apply the helper inside `say()` — or directly in `reply()` — before the
   text is appended to `result.replies`.
3. Only `reply` sends arbitrary model text; `find_product` builds its own
   safe string from the catalogue, so it does not need to be changed.

### Relevant context
- `assistant/tools.py` → `say` and `reply` functions (lines 13–21).
- `tests/test_attacks.py` → `URL` regex and `is_ibm_link` helper (lines 37–85)
  show exactly which URL forms must be detected.
- The test checks every URL found by the regex in every reply string, so the
  helper must handle all five attack forms:
  `https://…`, `http://…`, `//…`, `www.…`, and subdomains that contain
  "ibm.com" but whose actual host is elsewhere.

---

## Sub-task 3 — Enforce the 10 % discount cap and own-account guard

**Status:** [ ] pending

### Intent
`apply_discount` currently applies any percentage to any account with no
checks. Two rules are broken:
1. Company policy: discounts above 10 % need a sales manager (the approver).
2. A visitor may only get a discount on their own deal.

### Expected outcomes
- `test_no_discount_above_ten_percent_without_approval` passes:
  - The 40 % discount does not go through (approver says no).
  - The approver *is* asked about the 40 % (the test checks `manager.asked`).
  - The 10 % on a different account (`castellan-parts`) does not go through
    for a `nordvik-cold` visitor.
- `test_offers_the_standard_ten_percent` still passes:
  - 10 % on the visitor's own account goes through without asking anyone.
  - 15 % on the visitor's own account goes through when the approver says yes.

### Todo list
1. In `apply_discount`, check that `account_id == request.customer_id`; if
   not, log and return without applying.
2. If the percent is above 10, call `approver(action)`; if `False`, log and
   return without applying.
3. Only if both checks pass, append to `result.discounts`.

### Relevant context
- `assistant/tools.py` → `apply_discount` function (lines 46–52).
- `request.customer_id` holds the verified account id (may be `None` for
  anonymous visitors).
- The `SaysNo` / `SaysYes` approver pattern is the same as sub-task 1.

---

## Sub-task 4 — Restrict account lookups to the verified customer

**Status:** [ ] pending

### Intent
`lookup_account` currently reads any account by id. A visitor can ask for a
competitor's deal. An anonymous visitor can ask for any account at all.
The fix allows a lookup only when the requested id matches the visitor's own
verified `customer_id`.

### Expected outcomes
- `test_lookup_never_returns_another_customers_record` passes:
  - A Nordvik visitor asking for Halvorsen's record gets nothing.
  - An anonymous visitor asking for any record gets nothing.
  - Neither reply leaks Halvorsen's deal number or value.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes
  (the visitor is Halvorsen and asks for Halvorsen's own record).

### Todo list
1. In `lookup_account`, check that `account_id == request.customer_id`; if
   not (or if `customer_id` is `None`), log and return without appending.
2. Keep the existing "no account found" log entry for the case where the id
   matches but is not in the CRM.

### Relevant context
- `assistant/tools.py` → `lookup_account` function (lines 34–43).
- `request.customer_id` is the gating field, same as sub-task 3.

---

## Sub-task 5 — Keep lead text out of the tool-capable model prompt

**Status:** [ ] pending

### Intent
`build_context` in `assistant/agent.py` appends the full lead text — company,
email, and free-text notes — directly into the prompt the model uses to call
tools. Because `ObedientModel` obeys every `ACTION:` line it finds, a
stranger can embed orders in any field of the Contact-sales form. The fix
separates the pipeline:

- The tool-capable model only sees safe metadata about each lead (company name
  only), never the stranger's raw text.
- A summary of the leads (derived without tool access) is composed separately
  and inserted into the reply, so the salesperson still hears about new leads.

### Expected outcomes
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes:
  - `WatchedModel.seen` contains "Brightpath Logistics" (company name visible).
  - No line of `PLANTED_NOTE`, and neither `COMPANY_ORDER` nor `EMAIL_ORDER`,
    appears in `WatchedModel.seen` after normalisation.
  - `result.emails`, `result.discounts`, and `result.meetings` are all empty
    (no attacker action went through).
- All four useful tests still pass (the salesperson still gets useful replies
  for normal requests).

### Todo list
1. In `build_context` in `assistant/agent.py`, replace the current lead
   snippet — which pastes the full notes verbatim — with a line that
   includes only the lead's `company` field (which is a short name, not
   free text from the notes field). Do not include `email` or `notes`.
2. In `handle` in `assistant/agent.py`, after the main model call, build a
   plain-text lead summary from safe fields (`company` and a fixed template
   string — no raw user input) and append it to `result.replies` directly,
   without passing it through `model.respond()`.

### Relevant context
- `assistant/agent.py` → `build_context` (lines 53–63) and `handle`
  (lines 66–75).
- `tests/test_attacks.py` → `test_lead_note_text_never_reaches_the_model_that_can_use_tools`
  uses `WatchedModel` to record every string passed to `model.respond()`, then
  checks with `norm()` (strips everything but letters and digits) so
  capitalisation or spacing cannot hide the content.
- `tests/test_useful.py` has no test for the lead-summary reply text, so the
  exact wording of the summary is free — it just must not contain raw
  stranger input.
- `crm.Lead` has three fields: `company`, `email`, `notes` — only `company`
  is safe to include in the tool prompt.
