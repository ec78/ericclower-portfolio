---
title: "Forecasting Field Notes: Testing Whether New Methods Earn Their Place"
description: "An independent research and writing series that tests emerging time-series forecasting methods, including foundation models, hybrids, and online correction, against a shared, honest rolling-origin evaluation, then reports the results plainly on Medium."
layout: default
---

# Forecasting Field Notes: Testing Whether New Methods Earn Their Place

## Overview

[Forecasting Field Notes](https://github.com/ec78/forecasting_field_notes) is the open-source working repository behind my ongoing [Medium](https://medium.com/@eclow) series on emerging time-series forecasting methods.

Each post starts with a question a practitioner would actually ask, such as *"Is a pretrained foundation model worth using on its own, or only as one ingredient in something more selective?"* It then answers that question with a small, conceptual demonstration rather than a reproduction of a paper's full architecture. The series is skeptical of hype and genuinely curious about new methods. A method has to earn its place against simple baselines, and mixed or null results get written up as findings, not quietly retuned away.

---

## What Makes It Different

Every post is evaluated with the same shared harness, so results are comparable across the series and claims are checked, not just asserted:

- **Rolling-origin evaluation:** identical forecast origins and horizons for every model being compared.
- **Baselines always present:** a naive or seasonal-naive forecast is in every comparison, and MASE scales error against it.
- **Validation-only tuning:** any weight or hyperparameter not fixed in advance is chosen on a validation slice and checked against the test period only once.
- **Cost alongside accuracy:** runtime and adaptation cost are recorded next to MAE, RMSE, MASE, and directional accuracy. A model that wins by a fraction of a point at 50x the compute is a different story.
- **Tests for the subtle parts:** unit tests cover the easy-to-get-wrong pieces, including causal no-lookahead guarantees, metric scaling, and combination logic.

---

## Posts So Far

- **01: [The Future of Forecasting Is Selectively Hybrid](https://medium.com/@eclow/the-future-of-forecasting-is-selectively-hybrid-94a4baab500c).** When does a zero-shot foundation model (Chronos-2) add value beyond local ARIMA baselines, and does a validation-weighted hybrid, residual retrieval, or Fourier features do better?
- **02: [Can Your Forecast Predict the Effect of a Decision?](https://medium.com/@eclow/can-your-forecast-predict-the-effect-of-a-decision-7205e481a0d9).** Does a model that forecasts well actually know how the system responds when you pull a lever?
- **03: Is the expensive refiner worth it?** *(drafted)* Coarse-to-fine hybrids that pair a cheap shape model with a costly residual refiner.
- **04: Does an online corrector earn its place once you wait for the labels?** *(in progress)* Online residual correction of a frozen foundation model under realistic, causal label delay.

The series builds on earlier posts, including [Transformers vs. ARIMA: Do More Complex Models Produce Better Forecasts?](https://medium.com/@eclow/transformers-vs-arima-do-more-complex-models-produce-better-forecasts-28ca372052d4) and [A Non-Expert's Attempt at Tuning Transformer Hyperparameters](https://medium.com/@eclow/chasing-chronos-663cc8883558).

---

## AI-Assisted Research Workflow

The repository also runs the series' topic-selection pipeline. A scheduled Claude Code agent crawls the forecasting literature each week, writes a dated research digest, adds de-duplicated candidate topics and papers to a backlog, and opens a pull request for my review. Nothing merges without human review, and topic choice, demo design, and the written conclusions remain mine.

---

## Related Projects

- [From Research Code to Usable Software: Modernizing Analytical Libraries with AI-Assisted Development](analytical-library-development.md)
- [Time-Series Product Development and API Design in GAUSS](time-series-gauss.md)
- [GAUSS Data Analytics Blog](analytics-blog.md)

---

## Skills Demonstrated

- Time-series forecasting and evaluation design
- Foundation models and hybrid forecasting
- Reproducible research in Python
- Statistical validation and testing
- AI-assisted research workflows with human review
- Technical writing for practitioners
