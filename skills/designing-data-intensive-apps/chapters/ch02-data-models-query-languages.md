# Chapter 2: Data Models and Query Languages

## Core Idea
Pick the data model by the **shape of the relationships** in your data — one-to-many trees → document, moderately interconnected → relational, "anything can relate to anything" → graph — because every model makes some usage easy and some awkward, and the model shapes how you think about the problem, not just how you store it.

## Frameworks Introduced

- **The Relationship-Shape Decision Rule**: the chapter's central selection criterion.
  - When to use: choosing a datastore, or deciding whether a proposed schema fits its store.
  - How: characterize your dominant relationships. **One-to-many / tree-structured, whole tree loaded at once** → document model. **Many-to-one and many-to-many present** → relational. **Highly interconnected, anything potentially related to everything** → graph. Kleppmann's exact ranking for highly interconnected data: *"the document model is awkward, the relational model is acceptable, and graph models are the most natural."*
  - Failure mode: data becomes **more** interconnected as features are added. A model that fits v1 may not fit v3 — the résumé example goes from a clean tree to many-to-many the moment you add "organizations as entities" and "recommendations."

- **Schema-on-read vs schema-on-write**: the accurate framing of the "schemaless" claim.
  - When to use: any argument about whether to enforce a schema.
  - How: document DBs are *not* schemaless — the reading code assumes structure, so there is an **implicit schema, just not enforced by the database**. Schema-on-read ≈ dynamic/runtime typing; schema-on-write ≈ static/compile-time typing. Choose schema-on-read when data is genuinely **heterogeneous**: many object types impractical to table each, or structure controlled by external systems that may change at any time. Choose schema-on-write when all records are expected to share structure — the schema then documents *and* enforces it.

- **Declarative over imperative querying**: why SQL beat CODASYL, restated as a general principle.
  - When to use: designing any query interface or evaluating a query API.
  - How: a declarative language specifies **the pattern of the result**, not the algorithm. This (a) hides engine internals so performance can improve without query changes, (b) permits automatic optimization *because* the language is more limited, (c) parallelizes — imperative code pins an execution order, declarative code does not.
  - Why it works: **you only need to build a query optimizer once, and every application benefits.** Handcoding an access path for one query is easier than writing a general optimizer, but the general solution wins long-term.

- **Normalization = removing duplication of human-meaningful data**: store an ID, not the string.
  - When to use: deciding between a foreign key/reference and an inlined value.
  - How: the ID has **no meaning to humans, so it never needs to change**. Anything meaningful to humans may need to change, and if duplicated, every copy must be updated — write overhead plus inconsistency risk. Rule of thumb: *if you're duplicating values that could be stored in one place, the schema is not normalized.* (Normal-form distinctions are "of little practical interest.")
  - Secondary benefits of IDs: consistent spelling, disambiguation, localization, better search (a region list encodes that Seattle is in Washington; the string `"Greater Seattle Area"` does not).

## Key Concepts
- **Impedance mismatch**: the awkward translation layer between objects in application code and relational tables. ORMs reduce boilerplate but can't erase the difference.
- **Locality**: a document is stored as one continuous string, so fetching the whole thing is one read. Applies **only** if you need large parts of it at once.
- **Shredding**: splitting a document-like structure across multiple tables — leads to cumbersome schemas and complicated application code when the data really is a tree.
- **Access path** (hierarchical/network model): the manual chain of pointers you had to follow to reach a record. The relational query optimizer's plan is the same thing, chosen automatically.
- **Polyglot persistence**: relational and nonrelational stores used side by side, each for what it fits.
- **Property graph**: vertices (id, in-edges, out-edges, properties) and edges (id, tail vertex, head vertex, **label**, properties). Any vertex may link to any other; traversal works forward and backward.
- **Triple-store**: all data as `(subject, predicate, object)`. Object is either a primitive (→ predicate/object = a property key/value) or another vertex (→ predicate = edge label).
- **Datalog**: `predicate(subject, object)` facts plus **rules** that derive new predicates and may recurse. Rules compose and are reusable across queries.
- **Derived/nonsimple domains**: Codd's original relational model already allowed nested relations as values — JSON-in-SQL is a 30-year-late rediscovery.

## Mental Models
- Think of every application as **layered data models** (app objects → general-purpose model → bytes → physical media), where each layer's job is to hide the one below behind a clean model.
- Use the **CSS analogy** to justify declarative anything: `li.selected > p { background: blue }` self-corrects when the class is removed and gets faster when browsers improve; the equivalent imperative DOM loop does neither. Databases are the same argument.
- Treat "we don't need joins" as a claim with an expiry date — check whether the *next three features* introduce many-to-many.
- Graph models are the **evolvability** play: adding a new entity type means adding vertices and edge labels, not migrating a schema.

## Anti-patterns
- **Calling document databases "schemaless"** — misleading; it's schema-on-read, and pretending there's no schema just means it's undocumented.
- **Large documents / size-increasing writes**: the DB usually loads the entire document even to read a field, and an update that changes encoded size rewrites the whole thing. Keep documents small.
- **Emulating joins in application code** at scale: multiple round trips, moves complexity into the app, usually slower than the DB's specialized join code.
- **Denormalizing to dodge joins** without owning the consequence: the application now must keep the denormalized copies consistent.
- **Assuming a schema change means downtime**: most RDBMSes run `ALTER TABLE` in milliseconds. MySQL is the notable exception (copies the whole table). The genuinely slow part is the `UPDATE` backfill — which you can skip by defaulting to NULL and filling at read time, exactly like a document DB would.
- **Reinventing SQL by accident**: MongoDB's MapReduce required two carefully coordinated JS functions and blocked the optimizer, so MongoDB 2.2 shipped the declarative aggregation pipeline — "a NoSQL system may find itself accidentally reinventing SQL, albeit in disguise."

## Reference Tables

| Question | Document | Relational | Graph |
|---|---|---|---|
| One-to-many trees | Native (nested) | Shredding across tables | Fine |
| Many-to-one / many-to-many | Weak or no joins | Native | Native |
| Schema | Schema-on-read | Schema-on-write | Schema-on-read |
| Locality | Strong, if whole doc used | Needs interleaving (Spanner) / index cluster tables (Oracle) / column families (Bigtable) | n/a |
| Refer to nested item | Awkward ("2nd item in positions of user 251") | Direct by key | Direct by vertex id |

| Graph query language | Model | Character |
|---|---|---|
| Cypher | Property graph (Neo4j) | Arrow pattern matching; `-[:WITHIN*0..]->` = "follow zero or more times" |
| SPARQL | RDF triples | Predates Cypher; Cypher borrowed its pattern matching. Even more concise |
| Datalog | `predicate(subject, object)` | Build up rules a piece at a time; rules reusable and recursive |
| SQL `WITH RECURSIVE` | Relational | Possible since SQL:1999, but clumsy |

## Worked Example — "people who emigrated from the US to Europe," in 4 lines vs 29

Cypher:
```cypher
MATCH
  (person) -[:BORN_IN]->  () -[:WITHIN*0..]-> (us:Location {name:'United States'}),
  (person) -[:LIVES_IN]-> () -[:WITHIN*0..]-> (eu:Location {name:'Europe'})
RETURN person.name
```

SPARQL — same query, even shorter:
```sparql
SELECT ?personName WHERE {
  ?person :name ?personName.
  ?person :bornIn  / :within* / :name "United States".
  ?person :livesIn / :within* / :name "Europe".
}
```

The same query in SQL needs `WITH RECURSIVE` and runs **29 lines**: build `in_usa` by seeding on the US vertex and repeatedly unioning tail vertices of incoming `within` edges; build `in_europe` the same way; derive `born_in_usa` and `lives_in_europe`; finally join the two sets.

The difficulty is structural, not syntactic: **in relational queries you know the joins in advance; in graph queries the number of traversals is not fixed** — a `LIVES_IN` edge may point at a street, city, district, region, state, or country. Kleppmann's conclusion: *"If the same query can be written in 4 lines in one query language but requires 29 lines in another, that just shows that different data models are designed to satisfy different use cases."*

## Key Takeaways
1. Choose the model from relationship shape, and re-check it when features add interconnection — data trends toward *more* connected, never less.
2. "Schemaless" means schema-on-read. The schema still exists; decide deliberately whether the DB or your reader enforces it.
3. Prefer declarative query interfaces — they survive engine improvements, optimize automatically, and parallelize.
4. Store IDs, not human-meaningful strings, for anything shared: IDs never need to change.
5. Document locality pays off only when you read most of the document; it costs on large docs and size-changing writes.
6. Relational and document models are converging (JSON in PostgreSQL/MySQL/DB2; joins in RethinkDB) — a hybrid is the likely future, and that's good.
7. Graph databases are **not** CODASYL redux: no nesting schema, direct access by vertex ID or index, unordered vertices/edges, and declarative query languages.

## Connects To
- **Ch 3**: how these models are actually implemented — storage engines, locality, column families.
- **Ch 4**: schema evolution done properly; the problems with JSON as an encoding.
- **Ch 10**: MapReduce in full, and Pregel-style graph processing.
- **Ch 12**: systematic treatment of denormalization, caching, and derived data — deliberately deferred here.
