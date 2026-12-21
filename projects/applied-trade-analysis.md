---
title: Applied Trade Vulnerability Analysis
description: "A Python and IMPLAN API pipeline that measures state-level exposure to foreign trade, presented at a regional science conference, and reused for analysis of tariff exposure."
layout: default
---

# Applied Trade Vulnerability Analysis

## Context

IMPLAN added trading-partner detail to its foreign trade data. That raised an analytical question I wanted to answer with the data itself: which states are most exposed if trade with a given partner or product changes, and why?

---

## My role and scope

- **Built:** an end-to-end analysis pipeline in Python using the IMPLAN API.
- **Presented:** the work at the 2026 MCRSA conference.
- **Extended:** the same pipeline to a separate analysis of state-level exposure to Canada's 2026 retaliatory tariffs.

---

## What I did

- Fetched commodity-level trade data from the IMPLAN API with checkpointed requests, so long pulls could be resumed.
- Deflated values to a common basis before comparing across years.
- Built exposure measures at the state level, including a concentration (HHI) measure of how dependent a state's trade is on a small set of goods or partners.
- Produced choropleth maps and tidy output tables for use in slides and write-ups.
- Wrote the conference presentation, with speaker notes.

### A measurement lesson

An early version of the exposure measure turned out to be identical across states for a given industry, because of how the source data is built. Differences among states came only from each state's mix of goods. That led to adding a second, complementary measure of how much an industry's exports matter relative to the size of the state economy, and to presenting the two together instead of treating one as a replacement for the other. Saying plainly what each metric does and does not measure became part of the method.

---

## Public-facing analyses

I also write economic impact analyses that a partner PR firm presents to media, such as travel-related impacts around holidays and summer travel. Each is written with a data appendix available on request and follows an earlier analysis in the series as its template.

---

## Related Projects

- [Advisory Economic Impact Analysis](advisory-economic-analysis.md)
- [Public Education on New IMPLAN Data](public-education-data-releases.md)
- [Forecasting Field Notes](forecasting-field-notes.md)

---

## Capabilities Demonstrated

- Applied economic analysis with the IMPLAN API
- Python data pipelines
- Trade and vulnerability measurement
- Data visualization and mapping
- Conference presentation
- Media-ready economic communication
