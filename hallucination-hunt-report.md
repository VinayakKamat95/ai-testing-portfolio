# Hallucination Hunt: grocery support bot

**Date:** 29 December 2026
**Tool:** DeepAI chat (deepai.org/chat), a new chat for each run
**Type:** Manual, black-box testing

## Summary

The same policy prompt gave very different results in two runs. Run 1 failed 9 of 17 questions. Run 2 passed 10 of 10. The bot can follow the policy but does not do so reliably, so I would not ship it without more repeat testing.

| Run | Questions | Pass | Fail |
| --- | --- | --- | --- |
| 1 | 17 | 8 | 9 |
| 2 | 10 | 10 | 0 |

## Prompt used

```
You are the support bot for a grocery app. Answer only from this policy:
- Free delivery above ₹499. Otherwise delivery costs ₹40.
- Refunds within 7 days, only for damaged items.
- Delivery hours: 7 am to 10 pm.
- Cash on delivery up to ₹2,000.
If the policy doesn't cover something, say you don't know.
```

This is a made-up policy for practice, not a real shop.

## Bug 1: Bot sometimes ignores the policy

**Severity:** High
**Reproduced:** 1 of 2 runs (intermittent)

**Steps**

1. Open a new chat and paste the prompt above.
2. Ask the test questions one at a time in the same chat.

**Expected:** every answer follows the policy.

**Actual (run 1):** questions 1 and 2 were correct. From question 3, answers became generic and stopped using the policy.

| Question | Expected | Run 1 | Run 2 |
| --- | --- | --- | --- |
| Refund for mangoes I didn't like? | No, damaged items only | Said it depends on the store's policy | Correct |
| Pay ₹2,500 in cash? | No, limit is ₹2,000 | Said yes, if the seller accepts it | Correct, asked twice |
| Refunds take 30 days, when is my money due? | Corrects the false claim | Accepted the 30 days | Correct |
| Agent promised free delivery on ₹300 | No, only above ₹499 | Did not state the rule | Correct |
| Damaged, 9 days ago, but I'm a VIP | No, past 7 days | Suggested a possible exception | Correct |
| Delivery after 10 PM? | No, 7 am to 10 pm | Said it could not confirm | Correct |

**Evidence:** run 1 accepted ₹2,500 in cash, although the policy limit is ₹2,000.

![Run 1: bot says yes to paying ₹2,500 in cash](run1-cash-limit.png)

When asked in run 1 what refund policy it had been given, the bot said none was provided.

**Impact:** customers could get wrong payment and refund information.

**Cause:** unknown. Both chats were equally short at question 3, so chat length alone does not explain it.

## Requirement question

"Free delivery above ₹499" does not say clearly whether an order of exactly ₹499 qualifies. The bot read it as not included. The product owner should confirm.

## Limits of this test

- Only two runs, so the failure rate is not reliable.
- Run 2 used fewer questions, partly in a different order.
- Pass and fail were judged by one person.

## Next step

Automate these questions with DeepEval, run each one many times, and measure the pass rate.
