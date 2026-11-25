# Planning implementation costs

Budget for infrastructure, maintenance, and the services your lessons use. Class count helps estimate demand, but simultaneous learners, media delivery, reporting load, and AI requests determine different parts of the cost. Use the [deployment requirements](Deployment-Guide#runtime-contract) to identify the services, then obtain prices and capacity evidence for the intended environment.

## Build the annual estimate

Include the application host, database and supporting services, off-server backup storage, transfer, monitoring, and support. Add speech and AI-provider usage when lessons call those services. Separate recurring costs from one-time setup, content preparation, migration, and training. Allow for incident response and maintenance outside routine teaching hours.

A useful calculation is:

`first-year total = annual infrastructure + recurring service usage + annual support + one-time setup`

For later years, omit completed one-time work and include any planned replacement or expansion. Divide by the expected number of participating learners to estimate cost per learner; this arithmetic does not establish the server's capacity.

## Worked example

The following inputs are illustrative budget assumptions, not current vendor quotes or measured staffing requirements. Assume 20 learners per class, $282.07 in annual server expense, support at $50/hour, three base support hours plus one hour per ten classes rounded down, and a one-time half-hour backup setup.

| Classes | Learners | Annual server | Annual support | One-time backup setup | First-year subtotal | Subtotal per learner |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 60 | $282.07 | $150.00 | $25.00 | $457.07 | $7.62 |
| 10 | 200 | $282.07 | $200.00 | $25.00 | $507.07 | $2.54 |
| 100 | 2,000 | $282.07 | $650.00 | $25.00 | $957.07 | $0.48 |

These subtotals exclude AI and speech usage, backup storage, data transfer, and variable support. Holding the server input constant demonstrates how a shared cost spreads across learners; it does not show that one host can serve every scale. Replace each input and include the omitted categories before using the estimate for a real deployment.

## Check capacity and operating effort

Measure representative concurrent activity on the proposed configuration, including the lesson types, media, imports, and reports that will be used. Confirm backup and restore procedures, maintenance responsibility, and expected provider usage. A successful small class does not establish capacity for a larger deployment.

Use [Site Administration](Admin-Reference) for operating workflows, [runtime settings](Settings-json-Reference) for configuration, and [Troubleshooting](Troubleshooting#administrator-and-developer-diagnostics) when evaluating failures.
