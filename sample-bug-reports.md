# Sample defect reports
All examples below are fictional and intended to demonstrate reporting style.

## BUG-001 — Checkout confirmation shown before payment succeeds
**Severity:** High  
**Environment:** Android app, test environment

**Steps**
1. Add an item to the cart.
2. Proceed to checkout.
3. Trigger a declined payment response.
4. Observe the confirmation screen.

**Expected:** The order should remain unpaid and a payment failure message should appear.  
**Actual (sample):** The UI displays an order confirmation despite the declined payment response.

## BUG-002 — Saved intake state is stale after resuming another session
**Severity:** High  
**Environment:** Web application, test environment

**Steps**
1. Start an intake conversation and leave one question unanswered.
2. Open a second chat and complete the same intake.
3. Return to the first saved chat.
4. Submit the pending answer.

**Expected:** The application should recognize the completed intake state.  
**Actual (sample):** The intake flow starts again from an earlier state.

## BUG-003 — API returns success for invalid required field
**Severity:** Medium  
**Environment:** API test environment

**Steps**
1. Send a create-policy request with the required `customerId` omitted.
2. Inspect the HTTP response and created record.

**Expected:** Validation error with no record created.  
**Actual (sample):** The API responds with a success status.

> These are illustrative examples, not observed defects in a real product.
