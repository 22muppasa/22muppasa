# ![Sashank Muppaneni | Computer Science at UIUC, class of 2029](assets/profile-header.svg)

**CS at UIUC · Backend systems, distributed infrastructure, and applied ML**

[Portfolio](https://22muppasa.github.io/smportfolio/) · [LinkedIn](https://www.linkedin.com/in/sashank-muppaneni-5926b422)

I build software where I can see what happens under load, after a crash, and when real data doesn't fit the happy path. My current work spans durable job execution, information retrieval, speech processing and full-stack applications. Expected graduation: May 2029.

## Systems & infrastructure

| Project | Engineering focus | Evidence |
| :--- | :--- | :--- |
| **[QueueForge](https://github.com/22muppasa/queueforge)** | PostgreSQL-backed distributed job queue, worker leases, fencing, retries and idempotency | [Crash-recovery demonstration](https://github.com/22muppasa/queueforge#crash-recovery-proof): in one fault-injection run, the worker executed twice but produced one durable demo effect. |
| **[CampusIndex](https://github.com/22muppasa/CampusIndex)** | Dependency-free Java 21 search engine, BM25, prefix trie, typo correction and snapshots | [Benchmark](https://github.com/22muppasa/CampusIndex#verified-benchmark): 2.0 ms p95 warm loopback HTTP queries on a 50,000-document synthetic corpus. |

## Applied ML & data

| Project | What I built |
| :--- | :--- |
| **[Disaster Tweet Triage](https://github.com/22muppasa/DisasterTweetAnalyzer)** | TF-IDF and logistic regression classification, priority scoring, FastAPI and a Leaflet incident map. [System documentation](https://github.com/22muppasa/DisasterTweetAnalyzer/blob/main/FINAL_SYSTEM_DOCUMENTATION.md). |
| **[Babel](https://github.com/22muppasa/babel)** | Browser-based speech-processing prototype: Django REST, local Whisper transcription, audio preprocessing, external translation and speech synthesis. |
| **[RecipeRecommender](https://github.com/22muppasa/RecipeRecommender)** | Flask/React ingredient search with progressive dataset ingestion, an inverted index and weighted ingredient ranking. |

## Product & web design

**[Wick n' Ore](https://github.com/22muppasa/Wick-n-Ore)** — restaurant website concept created for my XPerience consulting work, with React, motion, parallax and a component-based landing page.

**[WTM — What's the Move?](https://github.com/22muppasa/wtm)** — Expo/TypeScript activity-discovery prototype with a local demo, capture and ratings flow, and shared domain/state interfaces. The future Supabase schema is separate from the current local demo.

## What I'm exploring next

Reliable agent orchestration and local model-serving infrastructure — with an emphasis on state, scheduling, recovery and resource constraints, not just model API calls.

**Languages:** TypeScript, Python, Java, C++  
**Systems:** PostgreSQL, REST APIs, Docker, distributed job execution  
**Applied ML:** scikit-learn, Whisper, text classification and information retrieval
