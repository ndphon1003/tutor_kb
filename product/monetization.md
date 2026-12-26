# Monetization

## Status

**Confirmed:** Registration and Tutor connections are free in the MVP.

Tutor-paid connection fees for the later tutoring-post flow are **Planned post-MVP**. Pricing, charging event, payment mechanism and release date remain **TBD**.

## Confirmed free MVP

- Tutor Seekers use tutor search, tutor details, AI recommendations, and connection requests without a platform fee.
- Tutors may register, create a profile, and submit it for approval without a platform fee.
- A Tutor Seeker sends a connection request to a Tutor.
- The Tutor reviews the request and accepts or rejects it.
- Accepting a request is free.
- Contact information is revealed to both parties after acceptance.
- Tutoring fees are not subject to a platform commission in the MVP because booking and lesson payment are not yet managed by the platform.

No payment or credit balance is required to register, publish an approved Tutor profile, send a request, accept a request, create a connection, or unlock contact information in the MVP.

## Planned post-MVP posting-flow fees

The later matching path lets a Tutor Seeker publish a tutoring post and Tutors initiate applications or connection requests in response. The intended revenue model charges Tutors for connecting through this flow. See [Tutoring posts](../domain/job.md).

The charging event is **TBD**: applying/responding to a post, acceptance and contact unlock are not yet selected as the fee trigger. Payment must not be treated as automatically creating a connection or unlocking contact information. The future acceptance and contact-release rules require a reviewed design.

Whether fees use direct payments or connection credits, pricing, free allowances, packages, credit expiration, refunds for unsuccessful connections, purchase flow and rollout criteria are **TBD**. No previously discussed example price is an approved price. Monetization of the initial discovery flow is not part of this decision; it retains the free MVP rules above.

## Contact-data protection

Before a connection is accepted, contact information remains private. The platform must prevent connection requests and profile content from exposing phone numbers, email addresses, Zalo identifiers, social-media handles, or other contact channels. This protects user privacy in the free MVP and preserves a future credit boundary.

## Future options

The following are possible future revenue models and are not confirmed MVP requirements:

- Connection credits
- Tutor subscription plans
- Clearly labeled sponsored profile placement
- Paid advanced AI features
- Commission on lessons after in-platform booking, payment, and lesson confirmation exist

## Related domains

- [Connection request](../domain/application.md)
- [Payment](../domain/payment.md)
- [Tutor](../domain/tutor.md)
- [User](../domain/user.md)

