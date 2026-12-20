---
title: SDLC
parent: Test Process
nav_order: 1
---

# SDLC Development Models

Six common development models and the key difference between them: how work is organized, delivered and tested.

## Waterfall

Plan everything first, then build step by step.

> Requirements → Design → Implementation → Testing → Deployment → Maintenance

Development happens in a predefined order. One phase is completed before moving to the next.

**Best suited for:** projects where requirements are stable and well understood.

**Main weakness:** users may not see working software until late, so incorrect requirements can be expensive to discover.

**Testing impact:** test analysis and design can start early, but dynamic testing starts when executable software is available.

## V-Model

Link every development activity with a corresponding test activity.

> Requirements ↔ Acceptance Testing | System Design ↔ System Testing | Architecture ↔ Integration Testing | Component Design ↔ Component Testing

Development and testing activities are planned in parallel, with test levels linked to development work products.

**Best suited for:** projects with clear requirements and a strong need for verification, validation and traceability.

**Main weakness:** the model is relatively rigid, and late changes can be costly.

**Testing impact:** test analysis and design start early, before the corresponding executable software exists.

## Iterative

Build, test and improve through repeated cycles.

> Plan → Design → Build → Test → Evaluate → Improve → Next Iteration

The solution is developed through repeated cycles. Each iteration revisits and improves what already exists.

**Best suited for:** projects where requirements may evolve and feedback is needed during development.

**Main weakness:** rework may be needed, and total effort can be harder to predict.

**Testing impact:** testing happens in every iteration, and regression testing becomes increasingly important.

## Incremental

Deliver the product in small, usable parts.

> Requirements → Increment 1 → Increment 2 → Increment 3 → …

Each increment adds new functionality to the existing product until the system becomes complete.

**Best suited for:** projects where early delivery of working functionality is important.

**Main weakness:** integration becomes more complex and good architecture is essential.

**Testing impact:** each increment is tested together with existing functionality, increasing the need for regression testing.

## Spiral

Focus on risk and refine the solution through cycles.

> Planning → Risk Analysis → Engineering → Testing / Evaluation → Next Cycle

Development proceeds through repeated cycles driven by risk analysis and evaluation.

**Best suited for:** large, complex or high-risk projects.

**Main weakness:** it is complex and costly and requires strong risk-management expertise.

**Testing impact:** testing and prototyping can be used early to reduce uncertainty and evaluate risks.

## Agile

Adapt quickly and deliver in short cycles.

> Plan → Design → Build → Test → Deliver → Feedback → Next Iteration

Development is iterative and incremental, with frequent delivery, collaboration and feedback.

**Best suited for:** projects where requirements change or are not fully known.

**Main weakness:** scope and estimates may change, and strong collaboration and discipline are required.

**Testing impact:** testing is continuous throughout iterations, with strong emphasis on fast feedback and regression testing.

**Quick comparison**

## The Difference

| Model | Main idea | Pros | Cons | Testing impact |
| --- | --- | --- | --- | --- |
| Waterfall | Sequential | Simple, predictable | Inflexible, testing starts late | Dynamic testing later |
| V-Model | Development ↔ Testing | Early test planning, traceability | Rigid, costly changes | Testing planned from the start |
| Iterative | Improve | Early feedback, adapts over time | Rework possible, harder to estimate | Testing in every iteration |
| Incremental | Add | Early value, smaller deliveries | Integration complexity | Each increment tested + regression |
| Spiral | Risk | Strong risk management | Complex, expensive | Testing helps evaluate risks |
| Agile | Adapt | Flexible, fast feedback | Scope and estimates may change | Continuous testing |
