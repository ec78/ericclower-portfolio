---
title: Advisory Economic Impact Analysis
description: "Advisory studies for customers using IMPLAN: economic footprint and impact analyses, method reviews, and privacy-conscious data preparation with the IMPLAN API and Claude Code."
layout: default
---

# Advisory Economic Impact Analysis

## Context

Most of my work at IMPLAN has been about helping customers do economic impact analysis themselves. More recently, as my department's scope has grown toward advisory work, I have also started completing analyses directly for customers.

Advisory work puts the question the other way around. A customer does not need to learn the tool; they need a defensible answer they can put in front of leadership, a government audience, or the public. That raises the bar on method, documentation, and data handling.

Customer details are intentionally left out of this page.

---

## My role and scope

- **Led:** advisory economic footprint and impact studies for customers, including a footprint study for a large retail organization.
- **Responsible for:** analytical design, data preparation, modeling in IMPLAN, and interpretation of results.
- **Works with:** colleagues in Sales, Customer Success, and the economist team, and with customer staff who supply and review inputs.

---

## What I did

### Economic footprint study for a large retail organization

- Scoped what the study should measure: the ongoing footprint of existing operations, as distinct from the impact of new activity.
- Prepared store-level operating data, including headcount and compensation, using a privacy-preserving approach so the sensitive records were never exposed unnecessarily during AI-assisted cleaning.
- Compiled sales data by state and sector with Python, and modeled state-level results through the IMPLAN API.
- Reviewed a published third-party economic impact study of the same kind of organization and mapped its approach to IMPLAN concepts, including Industry Impact Analysis versus Industry Contribution Analysis and new-money versus contribution framing.
- Built a sample new-location analysis (construction, operations, and local industry and occupation effects) to show how the same data supports forward-looking questions.

<!-- CONFIRM before merging: final scope, delivery date range, and any outcomes you are comfortable stating publicly. No customer name, dollar figures, or results are included here. -->

### Why the method distinction matters

A contribution (footprint) analysis answers "how much does this organization already support in the region?" An impact analysis answers "what changes if something new happens?" Reports that blur the two overstate or understate results, and reviewers notice. A large part of the advisory value is stating clearly which question is being answered, what is held out as not new money, and what the numbers do and do not claim.

---

## Approach

- Decide the question first (contribution or impact), then the event design.
- Keep construction and ongoing operations separate.
- State assumptions, dollar years, and data sources in the deliverable.
- Treat sensitive customer data as sensitive during every step, including AI-assisted ones.
- Review every AI-assisted step by hand and check results against the source data.

---

## Related Projects

- [Responsible Education for Economic Impact Analysis](implan-responsible-education.md)
- [AI Connect for Customer Enablement and Demonstration Workflows](ai-connect-enablement.md)
- [Applied Trade Vulnerability Analysis](applied-trade-analysis.md)
- [API Enablement, Technical Demos, and MCP Evaluation](api-developer-education.md)

---

## Capabilities Demonstrated

- Advisory economic impact and contribution analysis
- IMPLAN modeling and API-based workflows
- Methodological review of third-party studies
- Python data preparation
- Privacy-conscious handling of customer data
- Clear communication of assumptions and limits
