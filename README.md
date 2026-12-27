![Sashank Muppaneni · Software engineering and design · Computer Science at UIUC · May 2029](assets/profile-header.svg)

I’m **Sashank**, a computer science student at the University of Illinois Urbana-Champaign, graduating in May 2029. I’m looking for software engineering internships. I build backend systems and design interfaces. I led four coding camps for 50+ students and reached the national top 10 in BPA UI/UX Design.

[**Interactive portfolio**](https://22muppasa.github.io/smportfolio/) · [**Résumé (PDF)**](https://22muppasa.github.io/smportfolio/Sashank-Muppaneni-Resume.pdf) · [Website gallery](Web-design.md) · [LinkedIn](https://www.linkedin.com/in/sashank-muppaneni-5926b422b/) · [Email](mailto:sashank.muppaneni@gmail.com)

## Selected work

**[RelayGate](https://github.com/22muppasa/RelayGate) · Go inference gateway** — [Run a four-step outage demo](https://github.com/22muppasa/RelayGate#run-the-demo) to see a failed backend, an exact cache hit and a streamed response. In a [five-second overload test](https://github.com/22muppasa/RelayGate/blob/main/benchmarks/README.md) with two mock backends, 1,482 requests completed and 1,018 received a 503. The 27.3 ms p95 covers successful responses only.

| Software engineering | Web & product design |
| --- | --- |
| **[QueueForge](https://github.com/22muppasa/queueforge)** · A PostgreSQL job queue with [approval checkpoints](https://github.com/22muppasa/queueforge/blob/main/docs/workflows.md). [Two executions left one durable effect](https://github.com/22muppasa/queueforge/blob/main/evidence/recovery-proof.md) after a worker crash. | **[XPerience Coding](https://22muppasa.github.io/smportfolio/#xperience)** · Switch between Staff and Family to see how sharing a student project changes the gallery. The interactive example uses fictional records. |
| **[CampusIndex](https://github.com/22muppasa/CampusIndex)** · Java 21 search with BM25 and typo correction. [1.956 ms p95](https://github.com/22muppasa/CampusIndex/blob/main/benchmarks/latest.md) for warm local HTTP on 50,000 synthetic documents. [24 ranking cases](https://github.com/22muppasa/CampusIndex/blob/main/benchmarks/relevance.md). | **[The Brew Barn](https://thebrewbarn.netlify.app/)** · [Customize a drink](https://thebrewbarn.netlify.app/menu) and refresh the guest cart. The [React storefront](https://github.com/22muppasa/BrewBarnBPA2025) works without a database. |
| **[GlucoGuard](https://github.com/22muppasa/GlucoGuard-ML)** · A neural classifier trained from a 100,000-row CSV and served with FastAPI. [Explore precision and recall](https://22muppasa.github.io/smportfolio/#glucoguard). [Model notes](GlucoGuard.md). | **[NECS 2026](https://necs2026.netlify.app/)** · An esports simulation that switches from an event countdown to [filterable match summaries](https://necs2026.netlify.app/replays) after the tournament. |

[<img src="assets/stellaraero.jpg" width="49%" alt="Stellar Aerospace website">](https://stellaraero.netlify.app/) [<img src="assets/thebrewbarn.jpg" width="49%" alt="The Brew Barn storefront">](https://thebrewbarn.netlify.app/)

## Experience & recognition

- **[XPerience Coding](https://22muppasa.github.io/smportfolio/#xperience) · President of Business** — Built a TypeScript operations platform for accounts, camp administration, messaging and project tracking. Coordinated instructors, schedules and curriculum. Advised local businesses on web design. [Visit XPerience](https://xperiencecode.netlify.app/).
- **[CLAIRE · Robotics](Projects.md#claire)** — Built resident and operator interfaces and a voice command flow. The team placed in the national top 100 of Samsung Solve for Tomorrow and received a $10,500 award.
- **Business Professionals of America** — Top 10 national finalist in UI/UX Design in 2025. [Explore the design gallery](Web-design.md).

## Backend, ML & product engineering

- **[LifeOS Boards](https://github.com/22muppasa/LifeOS-Boards)** · A standalone FastAPI and SQLite service for custom trackers. [Tests](https://github.com/22muppasa/LifeOS-Boards/blob/main/test_app.py) cover owner isolation, field validation and cursor pagination.
- **[Disaster Tweet Triage](https://github.com/22muppasa/DisasterTweetAnalyzer)** · A simulated review queue with text classification, priority scoring and a Leaflet map. [Model limitations](https://github.com/22muppasa/DisasterTweetAnalyzer/blob/main/MODEL.md).
- **[Babel](https://github.com/22muppasa/babel)** · Browser audio capture, Django REST, server-side Whisper transcription and external translation and speech synthesis.
- **[RecipeRecommender](https://github.com/22muppasa/RecipeRecommender)** · A Flask and React recipe finder with an inverted index and [deterministic ranking tests](https://github.com/22muppasa/RecipeRecommender/blob/main/backend/test_search.py). A [local benchmark](https://github.com/22muppasa/RecipeRecommender/blob/main/backend/benchmark_search.py) measured 1.413 ms p95 across 200 warm in-process searches on 5,749 recipes.
- **[What’s the Move?](https://github.com/22muppasa/wtm)** · An Expo prototype with local data. [Ranking tests](https://github.com/22muppasa/wtm/blob/main/tests/engine.test.ts) explore what happens when one person dislikes a group’s favorite activity.
- **[Wick n’ Ore](https://github.com/22muppasa/Wick-n-Ore)** · I rebuilt a restaurant concept’s mobile navigation and fixed 166 px of sideways overflow on a 390 px screen. [Keyboard and layout checks](https://github.com/22muppasa/Wick-n-Ore/blob/main/check_layout.py).
- **[stockAI](https://github.com/22muppasa/stockAI)** · Walk-forward evaluation in Python. On 406 historical forecasts, carrying the last close forward gave a slightly smaller error than a linear model. [Reproduce the comparison](https://github.com/22muppasa/stockAI#reproduce-the-result).

## Engineering notes

[Why accepted jobs can outpace completed jobs](https://22muppasa.github.io/smportfolio/#queueforge) · [How CampusIndex ranks results](https://github.com/22muppasa/CampusIndex/blob/main/docs/ALGORITHMS.md) · [How I evaluated GlucoGuard](GlucoGuard.md)

[Replaying an approved workflow](https://github.com/22muppasa/queueforge/blob/main/evidence/workflow-history.json) · [What changes without lab measurements](https://github.com/22muppasa/GlucoGuard-ML#how-much-do-the-lab-measurements-matter) · [Grayscale ResNet18 and Grad-CAM](Projects.md#ct-image-classification)

**Systems** · Go, TypeScript, Node.js, PostgreSQL, Java, Docker

**Data** · Python, scikit-learn, Whisper, FastAPI

**Interfaces** · React, Expo, CSS, interaction design
