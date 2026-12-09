# B09 – SQL vs NoSQL

**Course:** Team Project – IT, Vistula University
**Topic:** B09 – SQL vs NoSQL (relational and document databases)
**Track:** Basic (recorded presentation, about 57 minutes)

## Authors

| Student | Student ID | Individual contribution |
|---|---|---|
| Vladyslav Honcharenko | 79836 | Slides 1–21: introduction, history, relational model, SQL, JOIN, normalization, ACID, popular databases, NoSQL types, Redis, MongoDB, CRUD and aggregation, terminology, embedding vs referencing, `$lookup`; diagrams; narration of part 1 |
| Mikhail Shcherbin | 79831 | Slides 22–42: modelling rules, indexes, schema and schema validation, scaling, replication (sync vs async), ACID vs BASE, CAP theorem, consistency tuning and transactions in MongoDB, comparison, when to use which, common mistakes, summary, references; narration of part 2 |

## Links

- **YouTube recording:** https://youtu.be/nczsVlEg9YE
- **PowerPoint presentation (.pptx):** https://github.com/vistula-team-project-79831/B09-SQL-vs-NoSQL-Presentation/blob/main/presentation.pptx
- **GitHub repository:** https://github.com/vistula-team-project-79831/B09-SQL-vs-NoSQL-Presentation
- **Team repository (Vladyslav Honcharenko, 79836):** https://github.com/vistula-team-project-79836/B09-SQL-vs-NoSQL-Presentation

## Learning objectives

After the presentation you will be able to:

1. Explain the difference between the relational model and the document model
2. Read simple SQL queries and the same queries in MongoDB
3. Decide when to use a JOIN, embedding or references
4. Explain ACID, BASE and the CAP theorem in simple words
5. Choose a suitable database type for a real project

## Outline

1. What is a database? A short history
2. Relational databases and SQL: tables, keys, JOIN, normalization, ACID
3. NoSQL databases: four types, Redis, MongoDB documents, CRUD and aggregation
4. Data modelling: JOIN vs embedding vs references, `$lookup`, modelling rules, indexes
5. Schema and validation, scaling, replication (synchronous vs asynchronous), ACID vs BASE, CAP theorem
6. Consistency and transactions in MongoDB, comparison, when to use SQL or NoSQL
7. Common mistakes, key takeaways, references

## Repository contents

- `presentation.pptx` – editable slides with complete speaker notes (the notes match the recording)
- `doc/diagrams/` – diagrams made in draw.io: editable `.drawio` files (open at https://app.diagrams.net) and PNG exports
  - `01-relational-model` – online shop in four related tables
  - `02-document-model` – the same order as one MongoDB document
  - `03-nosql-types` – key-value, document, wide-column, graph
  - `04-scaling` – vertical vs horizontal scaling (sharding)
  - `05-cap-theorem` – CAP triangle with example databases
  - `06-embed-vs-reference` – embedding vs referencing in MongoDB
  - `07-decision-flow` – how to choose a database
  - `08-replication` – primary and replicas

The basic track does not require a working application; all code shown on the slides is short SQL, MongoDB shell and Redis examples that follow the official documentation.

## References

- Codd, E. F. (1970). A Relational Model of Data for Large Shared Data Banks. *Communications of the ACM*, 13(6).
- PostgreSQL Documentation – https://www.postgresql.org/docs/
- MongoDB Documentation – https://www.mongodb.com/docs/
- Redis Documentation – https://redis.io/docs/
- IBM – SQL vs. NoSQL databases: what's the difference? – https://www.ibm.com/think/topics/sql-vs-nosql
- Coursera – SQL vs. NoSQL: the differences explained – https://www.coursera.org/articles/nosql-vs-sql
- Baeldung – BASE meaning and the CAP theorem – https://www.baeldung.com/cs/db-base-meaning-cap
- Gilbert, S., Lynch, N. (2002). Brewer's conjecture and the feasibility of consistent, available, partition-tolerant web services. *ACM SIGACT News*.
- DB-Engines Ranking – https://db-engines.com/en/ranking
