# 0008: Emails with Resend

- **Date:** 2026-12-17
- **Status:** accepted

## Context
The site sends emails to the admin and to visitors, and later newsletters. The inbox marks a message when its email could not be delivered ([overview §5.9](../00-product/overview.md#59-contact)), so the site must learn about failed deliveries.

## Options considered
1. **Resend.** Free up to 3,000 emails per month and 100 per day, with one webhook. Then $20 per month for 50,000.
2. **Amazon SES.** About $0.10 per 1,000 emails. Cost: more setup, and delivery reports need other AWS services.
3. **Postmark.** Free up to 100 emails per month, then about $15 per month.

The prices of SES and Postmark come from third-party comparisons.

## Decision
Option 1, through Laravel's mail layer. A webhook reports emails that could not be delivered.

## Consequences
- The webhook must check the signature of each request.
- Tracking of opens and clicks stays off.
- The domain must be verified at Resend, so the [domain name (#2)](../00-product/open-questions.md) is needed first.
- The limit of 100 emails per day is enough for the MVP. It must be decided again for the Newsletter ([#12](../00-product/open-questions.md)).
