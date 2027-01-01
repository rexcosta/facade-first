# 4.4 Use case

**Function.** Apply a product rule. If there is no rule to apply, do not make a use case.

- "Get a product by its ID" is **not** a use case. The facade calls the repository directly.
- "Calculate an estimate of the expiry date of a product at a temperature" **is** a use case.
- A product rule that uses data from two repositories **is** a use case.

**Can use:** one or more repositories and the event hub.

**Do**

- Use only models as input and output.
- Make sure that a test can examine the rule independently.

**Do not**

- Only send the call to one repository method.
- Map network objects or database objects, or use data sources.
- Call actions, facades, or the internal parts of other use cases.
