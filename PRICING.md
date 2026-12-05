# ChordScribe pricing and Early Access proposal

**Status: proposed launch pricing — not currently available for purchase.**

ChordScribe is currently an early browser-based prototype. The live demo is free to try. Its current analysis ranks possible chord candidates across a whole recording; it does not yet produce a reliable time-ordered chord progression, tablature, staff notation, MIDI, cloud song library or user accounts.

## Proposed plans

| Plan | Proposed price | Intended scope |
|---|---:|---|
| Free Demo | $0 | Current prototype: browser recording, playback, local download and experimental whole-recording pitch/chord candidate analysis |
| Early Access | $3.99/month | Introductory paid beta tier with expanded access as paid features become available; exact usage limits and included features must be finalized before checkout |
| Early Supporter Lifetime | $39 one-time | Proposed limited offer for the first 100 supporters; license to a defined core product version and eligible updates |
| Creator | $5.99/month or $49/year | Planned full creator tier with expanded recording/analysis capacity, chord diagrams, notation/song breakdown features as they are implemented, playback/practice tools and saved projects |
| Lifetime | $99 one-time | Planned license to a defined core software version; not unlimited future cloud/AI processing |

## Pricing principles

1. Keep the current prototype free while its analysis remains experimental.
2. Be explicit about what works today versus what is on the roadmap.
3. Never imply that a proposed paid plan is already purchasable.
4. Define exact feature access and usage limits before taking payment.
5. Lifetime access covers the specified core version and stated updates, not unlimited third-party processing costs.
6. If future cloud or AI operations incur material per-use costs, use transparent fair-use limits or separately priced credits.
7. Publish billing cadence, renewal, cancellation, refund, privacy and license terms before checkout.

## Beta/demo monetization decision

The beta can be monetized, but not merely by displaying a price. Before accepting money, implement and test:

- Hosted checkout with a payment provider.
- Server-side verification of successful payments and subscription status.
- Customer entitlements that gate paid features.
- Subscription cancellation and renewal handling.
- Refund and failed-payment handling.
- Clear license terms and a support/contact path.
- A tested flow from checkout through access activation.

The existing beta interest form is not a payment flow. It sends an interest submission to the project inbox through FormSubmit and does not charge users, reserve a lifetime license or activate paid access.

## Current public-facing message

“Try the ChordScribe demo free. Join the beta interest list for testing invitations and updates. Paid Early Access is planned; checkout will open only after the paid features, limits and billing terms are ready.”

## Launch checklist

- [ ] Confirm which paid features are actually shipped.
- [ ] Select and configure payment provider.
- [ ] Implement verified webhooks and entitlement storage.
- [ ] Add account/access management if required by the paid product.
- [ ] Publish terms, privacy notice, cancellation and refund policy.
- [ ] Test monthly, annual, lifetime, cancellation, refund and failed-payment cases.
- [ ] Only then change “planned” pricing to “available” and begin charging.
