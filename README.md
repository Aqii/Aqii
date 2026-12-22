# Hi, I'm Aqib Ali

Backend developer based in High Wycombe, UK. Python, Node.js, PostgreSQL, Kafka and AWS since 2023, including remote contract work with Turing (Jun 2023–Jun 2025) alongside an operations role at Origin Global, where I lead a team of 10.

Most client code is private, so the public repos below are showcase versions with client details removed. Each one focuses on a real backend problem, the fix, and the trade-offs, with tests.

## Backend showcase projects

- [secure-task-api](https://github.com/Aqii/secure-task-api) — JWT auth, scrypt password hashing and owner-scoped queries, so users can never access another user's tasks.
- [kafka-order-events](https://github.com/Aqii/kafka-order-events) — keyed partitioning for per-order ordering, commit-after-success offsets, retries, idempotent handling and a dead-letter queue for poison messages.
- [postgres-api-optimisation](https://github.com/Aqii/postgres-api-optimisation) — fixing N+1 queries and slow pagination with composite indexes, batched queries and keyset cursors (51 queries down to 2 in the test case).
- [django-rest-jobs-api](https://github.com/Aqii/django-rest-jobs-api) — hashed bearer tokens, allow-listed filtering, capped pagination and `select_related` to avoid N+1.
- [aws-presigned-upload-demo](https://github.com/Aqii/aws-presigned-upload-demo) — direct-to-S3 uploads with presigned URLs, content-type allow-list and size/expiry limits.
- [api-idempotency-demo](https://github.com/Aqii/api-idempotency-demo) — Idempotency-Key replay with payload-hash checks, so client retries never create duplicates.
- [cv-analyser](https://github.com/Aqii/cv-analyser) — deterministic CV-to-role skill matching with Groq primary / Gemini fallback.

## Stack

Python · JavaScript / Node.js · Django · PostgreSQL · Kafka · AWS (S3, presigned URLs) · REST APIs · Docker · SQL

AWS Certified Solutions Architect – Associate.

## Contact

[LinkedIn](https://www.linkedin.com/in/aqib-ali-b58685150/)
