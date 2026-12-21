---
title: AI Connect for Customer Enablement and Demonstration Workflows
description: "Practical workflows built on IMPLAN's MCP server (AI Connect): a skills file for consistent customer deliverables, orientation prep automation, and demonstration projects for customer conversations."
layout: default
---

# AI Connect for Customer Enablement and Demonstration Workflows

## Context

AI Connect is IMPLAN's name for its MCP server, which lets an AI assistant look up IMPLAN data, search support content, and build and run saved IMPLAN projects. I evaluated the server early on (see [API Enablement, Technical Demos, and MCP Evaluation](api-developer-education.md)). I did not build it and I do not own it as a product.

This page covers what I built on top of it: workflows that make it useful for customer-facing teams, with the controls that responsible customer use needs.

---

## My role and scope

- **Built:** a skills file that governs how AI Connect deliverables are produced for customers.
- **Built:** workflow designs for orientation prep and customer-call demonstrations.
- **Trained:** internal teams on what to remember when using AI Connect and how it fits customer support, internal, and sales conversations.

---

## What I did

### A skills file for consistent, responsible customer deliverables

At my director's request, I wrote a skills file for people who use AI Connect to build projects for customers. It sets:

- IMPLAN branding, or client branding where appropriate, on everything produced
- A clear demonstration watermark so illustrative work is not mistaken for a finished study
- A source note stating where modeled inputs came from
- An approved release process for producing a final, consulting-style version without the watermark

Leadership reviewed and approved it before wider sharing.

### Orientation prep automation

I designed a workflow that prepares customer IMPLAN orientations. For each upcoming orientation, it builds a live-demo run sheet and a saved IMPLAN project that covers the fundamentals (regions and data sets, events, running an impact, and reading results) around a use case relevant to that customer. Customer context comes from the CRM, the customer type shapes the use case, and a scheduled weekly sweep covers the coming week. I validated the design with a dry run on a real upcoming orientation before scheduling anything.

### Demonstration projects for customer conversations

I used AI Connect to build saved demonstration projects tied to specific customer conversations: researching the account, picking the use case most likely to matter, building and running the model, and producing a branded, watermarked summary with a source note. Inputs that were assumptions are labeled as assumptions.

### Seeing what the tool actually does well

I reviewed my own AI Connect usage over a month, comparing chat sessions with Claude Code sessions, and built charts for an internal presentation. One spotlight walks through scoping and modeling an unusual industry question from a first prompt to saved projects in under half an hour, including a forward-linkage option that showed what AI and IMPLAN together can do that either alone cannot. The point of the spotlight was the process, not the results.

---

## What I learned

- A skills file is governance, not decoration. It is how a team gets consistent labeling, sourcing, and branding without relying on everyone remembering the rules.
- AI Connect is strong for lookups, project building, and first-pass analysis. It does not cover every IMPLAN function, and it is better to say so and route to the application than to approximate.
- Assumptions have to be visible. Anything the AI chose, rather than the customer supplied, gets labeled.

---

## Related Projects

- [API Enablement, Technical Demos, and MCP Evaluation](api-developer-education.md)
- [AI Workflow Adoption and Enablement](ai-learning-workflow-enablement.md)
- [AI-Assisted Support Site Modernization](support-site-modernization.md)
- [Advisory Economic Impact Analysis](advisory-economic-analysis.md)

---

## Capabilities Demonstrated

- MCP-based workflow design
- AI governance for customer-facing deliverables
- Automation design with Claude Code and scheduled tasks
- Customer onboarding and demonstration
- Internal enablement
