# Payment Domain

## Status

**Planned product domain:** Payments are part of the intended product scope.

No tutoring-fee payment feature or provider integration is confirmed by this page.

No payment provider or money-flow design has been selected. The planned payer for connection fees in the later tutoring-post flow is the Tutor; the detailed payment rules remain TBD.

Tutoring-fee payment, payout, refund, and platform commission are explicitly outside the MVP.

## Confirmed MVP payment boundary

- Tutor Seekers are not charged a platform connection fee in the MVP.
- Tutor registration, profile approval, connection requests, accepted connections, and contact-information unlock are free in the MVP.
- Contact information is unlocked after acceptance without payment.
- Tutoring fees are not subject to a platform commission in the MVP.

Tutor-paid connection fees for the later tutoring-post flow are planned post-MVP. The charging event, direct-payment versus credit mechanism, pricing, packages, payment integration, credit expiration and refund rules are **TBD**. See [Monetization](../product/monetization.md) for the owning product rules. The initial discovery flow has no payment dependency.

## To be defined

- Payee, settlement and any payer relationships beyond Tutor-paid posting-flow connection fees
- Relationship to jobs, applications, or sessions
- Supported currencies and amount representation
- Payment provider and integration boundary
- Authorization, capture, settlement, payout, refund, and dispute behavior
- Fees, commissions, taxes, and invoicing
- Payment statuses and idempotency rules
- Financial audit and retention requirements
- Handling of provider webhooks and failures
- Credit purchase, balance, ledger, expiration, and refund implementation

Do not implement payment behavior based on assumptions. Payment decisions require explicit product, legal, security, and technical review.

## Related domains

- [User](user.md)
- [Tutor](tutor.md)
- [Application](application.md)
- [Tutor connection and learning history](session.md)

