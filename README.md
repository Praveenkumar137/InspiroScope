# InspiroScope | Career Path Optimizer

**AI-driven career path optimization using machine learning algorithms and data analytics for personalized professional development**

![Academic Project](https://img.shields.io/badge/Academic_Project-May_2025-2563eb?style=flat-square) ![Documentation](https://img.shields.io/badge/Repository-Documentation-475569?style=flat-square)

A B.Tech Computer Science and Engineering team project at SRM Institute of Science and Technology, completed in May 2025. InspiroScope explores how technology can help learners discover relevant careers and build structured learning plans.

## Problem and solution

Choosing a career path can be difficult when job roles, skill requirements and learning options are fragmented across many sources. InspiroScope brings them together into a domain-driven guidance experience.

## Features described in the project report

- Domain selection for AI, web development, cybersecurity, data science and UI/UX.
- Career role and skill recommendations for the selected domain.
- Structured learning roadmaps and visual mind maps.
- Relevant courses and certification suggestions.
- Illustrative salary ranges and job role examples.

## Architecture

```mermaid
flowchart TD
    A[User selects domain] --> B[Validate and match domain]
    B --> C[Structured career data]
    C --> D[Roles and skills]
    C --> E[Learning resources]
    C --> F[Salary and job examples]
    D --> G[Recommendation interface]
    E --> G
    F --> G
```

## Technology and implementation evidence

| Component | Evidence in the report |
| --- | --- |
| User interface | HTML, CSS and JavaScript sample in Chapter 8 |
| Recommendation logic | JavaScript lookup using structured domain-to-career records |
| Career data | Embedded illustrative skills, courses, job examples and salary ranges |
| Proposed backend | Python, Flask/Django and SQLite/MySQL discussed in the design/specification; full backend files not yet available |
| Proposed extensions | ML-based recommendations and dynamic labour-market data |

The sample prototype uses a rule-based lookup rather than demonstrating a trained machine-learning model. The report discusses approximately 85% matching accuracy, but the evaluation dataset and reproducible test artifacts have not been supplied. Job examples and salary ranges in the sample are illustrative, not verified live listings or current salary data.

## Testing and limitations

The report discusses unit, integration and functional testing. The sample logic supports a recognized domain and displays a fallback message for unmatched input. Automated tests, the complete source code, model files and database schema are not currently included here.

## Next steps

- Add the original source files and setup instructions after verification.
- Build a reproducible API and database integration if not already present.
- Validate recommendation quality against a documented evaluation dataset.
- Replace sample career information with verified, dated data sources.

## Academic context

Final-year collaborative project, B.Tech CSE, SRM Institute of Science and Technology, May 2025. This repository is a portfolio-oriented documentation summary, not a claim of sole authorship or a complete runnable application. Full academic report and teammate registration details are intentionally not published.
