# Junction Checkout writing notes

Write for the customer building a lab ordering experience. Start with what the patient sees, explain what the customer needs to do, then show how Junction handles the order and the money.

## Voice and perspective

- **Address the customer as “you.”** Use “your backend” for API work and “your organization” for account ownership. Name the patient, Junction, and Stripe whenever responsibility changes hands.
- **Keep step headings in the customer's voice.** “Create or reuse a quote” makes the choice explicit. “Get a quote” can sound like a patient shopping for a price. Follow with “Start checkout,” “Collect payment,” and “Track the order.”
- **Be direct and specific.** Use short sentences, active verbs, and sentence case. Say “physician fee.” Use “Junction Checkout” in the tab and sidebar. Preserve exact API field names in backticks.
- **Assume ordinary competence.** State the prerequisite and its consequence. “Checkout requires an active payout account” is useful. A reminder to stay on the same team throughout a walkthrough adds friction without explaining a likely failure.
- **Describe the choices the API actually offers.** “The quoted price includes your addendum fees” explains what happens. Telling readers they can skip adding fees at checkout implies checkout accepts fee adjustments.
- **Separate requirements from recommendations.** “Dynamic quotes expire after seven days” describes product behavior. “We recommend refreshing catalog quotes daily” describes an integration strategy.

## Give each page a job

| Page | Reader's question | How to answer |
| --- | --- | --- |
| [Overview](../docs/checkout/overview.mdx) | Can I use this? | Lead with one patient payment. Cover modalities, eligibility, payment methods, and the two-way split. End with the quote-to-order steps. |
| Getting started | Can I place a test order? | Keep [dynamic](../docs/checkout/working-with-dynamic-quotes.mdx) and [static](../docs/checkout/working-with-static-quotes.mdx) walkthroughs separate. Take each from Sandbox setup through a verified order. Link to endpoints at the step that uses them. |
| [How pricing works](../docs/checkout/how-pricing-works.mdx) | What does the patient pay, and who receives it? | Start with the receipt. Break each line down by purpose, fixed amount or percentage basis, and payee. |
| Product guides | What should my integration do next? | Give each topic one home. Link to it from related pages with a short, actionable callout. |

Use three-column cards for modalities and payment methods, with network names inside each payment card. Use diagrams to trace money or show how web and mobile apps hand off to hosted checkout.

- **Use tables when the rows answer the same question.** They work well for comparisons, fields, and outcomes. Explain independent pricing factors such as administration fees and reflex testing in short paragraphs.
- **Show the value where readers need it.** In a request table, pair the field name with a literal value and its meaning, such as `walk_in_test` for walk-in testing. Check the schema and the product’s current support. A shared enum can include values unavailable in Junction Checkout.
- **Give shared claims balanced examples.** If both quote types support reuse, show how a cached dynamic quote serves several patients and how a contracted static quote does the same. One example per type in the comparison table is enough.

## Make each integration path usable on its own

- Put prerequisites and limitations next to the action they affect. A reader who starts on Collecting payment should see the payout account requirement there.
- Define domain terms on first use. An à la carte order is a custom panel the patient builds by selecting individual markers.
- Scope recommendations to the relevant quote type. Daily refreshes and refinements apply to dynamic quotes. A contracted static quote keeps its ID until it expires or Junction replaces it.
- Give Sandbox readers a way to verify results without setting up webhooks. For optional changes to a request, show exactly where to insert the code before submission.

## Explain what the example does

Describe the code in the present tense. Give an instruction only when the reader needs to act. At a handoff, name who takes the next step and keep the explanation next to the example. Check what the code actually does before describing it.

For example, “The script prints the checkout URL and payment deadline, then stops. In Sandbox, you can play the patient's role by opening the URL before the deadline and paying with a Stripe test card.” This makes it clear when the reader leaves the terminal and why.

Use one Mintlify `CodeGroup` per API example with tabs in this order — cURL (Bash), Python, TypeScript, Go, and Java. Keep each language's variable names consistent across steps. Check method names against the SDKs and request fields against the OpenAPI schema. Keep the setup instructions focused on the example. Avoid speculative SDK compatibility warnings and repeated advice to switch to cURL.

## Show when the walkthrough is complete

Tell readers what result confirms success. In the [static quote walkthrough](../docs/checkout/working-with-static-quotes.mdx), the matching order ID and status tell them the integration worked. They can stop there.

Keep the conclusion outside the numbered steps. Label extra exercises as optional. Lead with what readers can now do, then explain what carries over and what changes. For example, they can reuse a valid quote ID across patients, but each checkout needs its own session.

## Keep the story consistent

### Price the catalog before checkout

A valid quote can serve multiple patients and checkout sessions. Each patient gets a separate session. For dynamic pricing, [refresh known panel IDs daily](../docs/checkout/caching-quotes.mdx) for every offered configuration. Quote à la carte selections just in time. Junction preloads long-lived static quotes under contract.

Show the panel total without individual marker prices. **All quoted prices are pre-tax.** Junction calculates tax at checkout using the patient's residential address. Label service prices and Junction fees as illustrative. The Quote API is authoritative for the total sales price. For a two-way checkout, explain the order fee and the applicable physician fee. Junction keeps the internal allocation private. Explain how Junction spreads payment processing, operating, and platform data processing costs across orders, including the costs of complex panels with reflex codes.

In the illustrative breakdown, show a $146.19 order fee, a separate $7.00 physician fee, and $2.00 tax, totaling $155.19. Internally, distinguish lab service, phlebotomy draw, processing costs, and the customer's $10.00 [addendum](../docs/checkout/addendums.mdx). Show the order fee and physician fee on separate lines in the [receipt example](../docs/checkout/receipts.mdx). Show the internal order fee split as $131.29 for Junction, $4.90 for Stripe, and $10.00 for the customer. Junction adds the $0.15 instant payout fee on top of the customer’s share. Include it in Stripe’s $4.90 and keep the customer’s $10.00 intact. The two fees together make up the $153.19 pre-tax subtotal. Avoid suggesting that integrators can derive a fee from the illustration.

When explaining addendums, distinguish the two public lines. Physician services roll into the physician fee. All other addendum items roll into the order fee. Both examples include a $94 order fee and Junction's $7 physician fee. With [non-physician items](billing/addendum-order-fee.svg), the patient sees a $101 pre-tax subtotal and your share is $10. Adding [your $10 consultation](billing/addendum-line-items.svg) brings the physician fee to $17, the subtotal to $111, and your share to $20.

### Follow the patient through payment

Walk-in testing is supported. At-home phlebotomy and test kits are coming soon. A participating PSC can [hold a slot](../docs/checkout/holding-appointments.mdx) before payment. Distinguish lab pricing eligibility from support for checkout holds. Keep the payment flow table so future flows can be added as rows. For now, show only how web and mobile apps open [hosted checkout](../docs/checkout/collecting-payment.mdx#hosted-checkout) in a browser. Junction handles payment confirmation. Leave the internal Dashboard ordering prototype out of customer instructions.

Authorization lets Junction place the order. Verify the session's `order_id` before confirming it to the patient. Capture makes the receipt available through the API. Automatic email depends on the team's patient communication setting.

### Follow the money through payout

[Junction is the merchant of record](../docs/checkout/legal-relationships.mdx), appears on card statements, and handles refunds, disputes, sales tax filing, and remittance. The customer owns the Stripe payout account and authorizes Junction to manage it for Junction Checkout orders.

Distinguish the transfer into that account from the [daily bank payout](../docs/checkout/payouts.mdx). Junction initiates payouts of available funds at 8 AM Eastern. Bank posting can occur later. Point customers to Dashboard payout history for a status check. Use the [payout statements product guide](../docs/checkout/payout-statements.mdx) to explain how to reconcile orders, transfers, and deposits with a worked example. Keep download instructions, filters, and pagination in the [Management API reference](../docs/api-reference/checkout/management-api/payout-statements/list-payout-statements.mdx).
