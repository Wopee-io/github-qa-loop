# Demo issue: the text the agent reads

This is the body of the demo issue "Checkout: expired promo code is still accepted". The app is the FoodDash demo shop. On the `promo-expired` build the expired code SUMMER15 is accepted and takes its discount. On the fixed build it is refused. The counts in the recorded episode come from the runs, not from this file.

```text
Steps to reproduce
1. Open the shop, add one burger to the cart and go to checkout. The total is $17.44.
2. Enter the promo code SUMMER15.

Expected
SUMMER15 expired on 30 Nov. It is refused and the order does not change.

Acceptance criteria
1. Entering SUMMER15 shows "This code has expired".
2. The order total stays $17.44 after SUMMER15 is entered.
3. FREESHIP still applies: a "Promo FREESHIP -$2.99" line appears, the service fee stays $1.50 and the total becomes $14.45.
4. No promo line appears in the order summary for SUMMER15.

Test data
| Code     | State   | Expected                                                      |
| -------- | ------- | ------------------------------------------------------------- |
| SUMMER15 | expired | refused with "This code has expired"                          |
| FREESHIP | valid   | "Promo FREESHIP -$2.99" line, service fee $1.50, total $14.45 |
```

Before each recording the issue is created fresh from this text, added to the Project with the status "Ready for QA" and given one unrelated label. The previous demo issue is closed, not deleted.
