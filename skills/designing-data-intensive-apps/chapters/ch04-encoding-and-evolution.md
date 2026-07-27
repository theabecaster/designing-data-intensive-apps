# Chapter 4: Encoding and Evolution

## Core Idea
Because rolling upgrades mean old and new code run simultaneously, every encoding must provide **backward compatibility** (new code reads old data) *and* **forward compatibility** (old code reads new data) — and which one is hard depends entirely on which direction the data flows.

## Frameworks Introduced

- **Backward vs forward compatibility**: the chapter's organizing pair.
  - **Backward** — newer code can read data written by older code. *Normally easy*: as author of the new code you know the old format and can handle it explicitly.
  - **Forward** — older code can read data written by newer code. *Trickier*: it requires old code to **ignore additions** it doesn't understand, which the old code's authors had to anticipate.
  - When to use: any deploy that isn't atomic — server-side rolling upgrades (staged rollout), and client-side apps where the user may never install the update.

- **Compatibility direction by dataflow mode**: the practical decision rule.
  - **Databases** — need **both**. Writers and readers are different code versions during a rolling upgrade. Plus the extra snag below.
  - **Services (RPC/REST)** — you can assume **servers upgrade first, clients second**, so you need only backward compatibility on **requests** and forward compatibility on **responses**.
  - **Message passing** — need both, and the same unknown-field hazard as databases if a consumer republishes.

- **Data outlives code**: the observation that reframes schema migration.
  - When to use: deciding whether to migrate or to evolve.
  - How: you can replace an application version across the fleet in minutes. Five-year-old rows stay in their original encoding until explicitly rewritten. Rewriting a large dataset is expensive, so most DBs avoid it — relational DBs add a nullable column without touching existing rows and fill in nulls at read time (MySQL excepted, which often rewrites the table unnecessarily).
  - Result: **schema evolution makes the whole database appear to be encoded with a single schema even though storage holds many historical versions.**

- **Field tags (Thrift / Protocol Buffers)**: compatibility by numeric alias.
  - How: encoded records carry **tag numbers**, not field names, plus a datatype annotation. Therefore: you *can* rename a field freely; you *cannot* change its tag. New fields get new tags — old code sees an unknown tag and uses the datatype annotation to know how many bytes to skip (→ forward compatible). New code reads old data because tags keep their meaning (→ backward compatible).
  - Constraints that follow: any field added after initial deployment **must be optional or have a default** (else new code rejects old data); you can only remove **optional** fields; and **a retired tag number can never be reused**.

- **Writer's schema vs reader's schema (Avro)**: compatibility by name resolution instead of tags.
  - How: the writer encodes with whatever schema it has; the reader expects its own. They need only be **compatible**, not identical. The Avro library puts them side by side and translates — fields matched **by name**, so order doesn't matter; a field in the writer's but not the reader's schema is **ignored**; a field in the reader's but not the writer's is filled from the **reader's declared default**.
  - Constraint that follows: **you may only add or remove a field that has a default value.** Adding a field with no default breaks backward compatibility; removing one breaks forward compatibility. Avro has no `optional`/`required` — it has union types and defaults (`union { null, long }`, and `null` is only a valid default if it's the *first* branch).
  - Why it matters: no tag numbers means Avro is friendly to **dynamically generated schemas** — dump a relational DB to Avro, and when the DB schema changes, just regenerate; names still match. With Thrift/protobuf someone must hand-assign tags and never reuse a retired one.

- **RPC's location transparency is a lie**: the six ways a network request differs from a function call.
  1. A local call fails only on parameters you control; a network request can be lost, or the machine slow/unavailable — **outside your control**, so you must anticipate retries.
  2. A local call returns, throws, or hangs. A network request adds a fourth outcome: **timeout — you don't know whether it executed.**
  3. Retrying a request whose *response* was lost executes the action **twice** unless the protocol has idempotence/deduplication.
  4. Local call latency is roughly constant; network latency is **wildly variable**.
  5. Local calls pass pointers cheaply; network calls must encode everything — fine for primitives, problematic for large objects.
  6. Client and server may be in different languages, so datatypes must be translated (recall JavaScript and integers > 2⁵³).
  - Conclusion: *"there's no point trying to make a remote service look too much like a local object."* Part of REST's appeal is that it **doesn't hide** that it's a network protocol.

## Key Concepts
- **Encoding / serialization / marshalling** (and decoding/parsing/deserialization): translating between in-memory representation and a self-contained byte sequence. Note: **"serialization" also means something entirely different in transactions** (Ch 7) — the book uses *encoding* to avoid the clash. Encoding has nothing to do with encryption.
- **Object container file (Avro)**: embeds the writer's schema once at the head of a file of millions of records — self-describing, readable without code generation.
- **Schema registry / database of schema versions**: how a DB-stored record finds its writer's schema (version number per record → look up schema). Doubles as documentation and as a **compatibility checker before deploy**.
- **Variable-length integers**: Thrift CompactProtocol/Avro pack small numbers into few bytes (−64..63 in one byte, −8192..8191 in two), using the top bit as a continuation flag.
- **`required` vs `optional`** (Thrift/protobuf): identical on the wire — `required` only enables a runtime check.
- **`repeated` (protobuf)**: the tag simply appears multiple times. Consequence: an **optional field can be safely promoted to repeated** — new code reading old data sees a 0- or 1-element list; old code reading new data sees only the last element. Thrift's dedicated `list` can't do this, but supports nested lists.
- **Message broker**: buffers when the recipient is down/overloaded, redelivers after a crash, hides the recipient's address, fans one message out to many recipients, and decouples sender from recipient. One-way and asynchronous.
- **Actor model / distributed actor frameworks**: state encapsulated per actor, communicating by async messages. Location transparency works *better* here than in RPC — **the model already assumes messages can be lost**, even in-process.

## Mental Models
- Writing to a database is **sending a message to your future self** — which is why backward compatibility is non-negotiable there.
- Treat the schema as **documentation that cannot go stale**, because decoding requires it.
- When choosing a format, ask "who has to agree?" — across organizations, *"the difficulty of getting different organizations to agree on anything outweighs most other concerns,"* so JSON/XML/CSV win regardless of elegance. Internally, there's no such pressure, so pay for compactness.

## Anti-patterns
- **Language built-in serialization** (Java `Serializable`, Ruby `Marshal`, Python `pickle`) for anything non-transient: locks you into one language, allows **arbitrary class instantiation → remote code execution** if an attacker controls the bytes, treats versioning as an afterthought, and is notoriously slow and bloated.
- **Losing unknown fields on read-modify-write**: old code reads a record containing a new field it doesn't know, decodes into model objects, re-encodes, and **silently drops the field**. The encoding formats preserve unknown fields; your application-level object mapping may not. *"Solving this is not a hard problem; you just need to be aware of it."*
- **Adding a new `required` field**: new code will reject every record written by old code.
- **Reusing a retired tag number**: old data carrying that tag will be misinterpreted.
- **Widening a datatype and assuming safety**: 32→64-bit integer is fine for new-reads-old (zero-fill), but old code reading new data still has a 32-bit variable and will **truncate**.
- **Numbers in JSON**: no integer/float distinction, no precision spec. Integers > 2⁵³ break in JavaScript — Twitter's API ships every tweet ID **twice**, once as a number and once as a decimal string, to work around it.
- **Binary strings in JSON/XML**: unsupported, so people Base64-encode — hacky and **+33% size**.
- **Assuming binary-JSON variants buy much**: the MessagePack encoding of the chapter's example is **66 bytes vs 81** for textual JSON. Schema-driven formats get the same record to **32–34 bytes** — because they can omit field names entirely.

## Reference Tables

| Format | Schema | Example size | Evolution mechanism |
|---|---|---|---|
| JSON (text, no whitespace) | Optional | 81 B | Convention only |
| MessagePack | None | 66 B | Field names still embedded |
| Thrift BinaryProtocol | Required | 59 B | Field tags |
| Thrift CompactProtocol | Required | 34 B | Field tags + varints + packed type/tag byte |
| Protocol Buffers | Required | 33 B | Field tags |
| **Avro** | Required | **32 B** | Writer's/reader's schema resolution **by field name** |

| Change | Thrift / protobuf | Avro |
|---|---|---|
| Rename field | ✅ free (tags carry meaning) | ⚠️ via reader-side **aliases** — backward compatible only |
| Add field | ✅ new tag, must be optional/defaulted | ✅ must have a default value |
| Remove field | ✅ only if optional; never reuse the tag | ✅ only if it had a default value |
| Add union branch | n/a | ⚠️ backward compatible only |
| Dynamically generated schemas | ❌ tags must be hand-assigned | ✅ design goal |

| Approach | Character |
|---|---|
| **REST** | Not a protocol — a design philosophy built on HTTP: URLs identify resources; uses HTTP cache control, auth, content negotiation. Debuggable with `curl`, vast tooling ecosystem. Predominant for **public** APIs. |
| **SOAP** | XML protocol that *avoids* HTTP features; sprawling WS-* standards; WSDL isn't human-readable, so you depend on codegen and IDEs; cross-vendor interop is a known problem. Still in large enterprises, out of favor elsewhere. |
| **Modern RPC** (gRPC, Thrift, Finagle, Rest.li, Avro RPC) | Explicitly *not* pretending to be local: **futures/promises** for async failure and parallel fan-out, **streams** (gRPC) for multi-message calls, **service discovery**. Better performance than JSON-over-REST. Mainly for **intra-organization** calls in one datacenter. |

## Worked Example — evolving one record across all three formats

Starting record:
```json
{ "userName": "Martin", "favoriteNumber": 1337, "interests": ["daydreaming", "hacking"] }
```

Thrift IDL / protobuf — note tags carry the meaning:
```thrift
struct Person {
  1: required string       userName,
  2: optional i64          favoriteNumber,
  3: optional list<string> interests
}
```
```protobuf
message Person {
  required string user_name      = 1;
  optional int64 favorite_number = 2;
  repeated string interests      = 3;
}
```

Avro IDL — note no tags anywhere, and null must be an explicit union branch:
```
record Person {
    string               userName;
    union { null, long } favoriteNumber = null;
    array<string>        interests;
}
```

**Now add `photoUrl` while a rolling upgrade is in flight.**

- *protobuf*: assign tag `4`, mark it `optional`. Old code hits tag 4, doesn't recognize it, reads the datatype annotation, skips exactly that many bytes → forward compatible. New code reading old records finds tag 4 absent → backward compatible. Had you marked it `required`, the second case would **fail on every pre-existing record**.
- *Avro*: add `photoUrl` **with a default**. A new reader against an old writer fills in the default; an old reader against a new writer ignores the extra field. Add it *without* a default and new readers break on old data.
- *JSON, no schema*: nothing enforces anything. It works until an old service does read-modify-write, decodes into a model object that has no `photoUrl` slot, re-encodes, and **the field is gone** — the Figure 4-7 failure.

**Then rename `userName` → `handle`.** protobuf: free, tag 1 is unchanged. Avro: needs a reader-side alias, and that's backward compatible only — an old reader will not find `handle`.

## Key Takeaways
1. Ask which compatibility direction your dataflow needs before choosing a format — services need only one direction; databases and message queues need both.
2. Never use language-native serialization for persisted or transmitted data: it's a security hole and a language lock-in.
3. Schema-driven binary formats roughly halve size versus binary JSON, because they drop field names — and give you a compatibility contract you can check **before deploying**.
4. Use tags (protobuf/Thrift) when schemas are hand-maintained; use Avro when schemas are **generated** from something else that changes.
5. Every added field needs a default or must be optional; every removed field must have been optional/defaulted; retired tags stay retired forever.
6. Guard read-modify-write paths against dropping unknown fields — that's an application-level bug the format can't fix for you.
7. Don't build abstractions that hide the network. Retries need idempotence, timeouts mean "unknown," and latency is variable by orders of magnitude.
8. Keep a schema registry regardless of format — it's documentation that can't drift, plus a pre-deploy compatibility gate.

## Connects To
- **Ch 1**: this is the concrete mechanism behind *evolvability*, and what makes rolling upgrades (tolerating machine loss) possible.
- **Ch 2**: schema-on-read vs schema-on-write, revisited — schema evolution gives schema-on-read's flexibility **plus** guarantees and tooling.
- **Ch 3**: Parquet/columnar as the right encoding for immutable archival dumps.
- **Ch 8**: the timeout-means-unknown problem, in full.
- **Ch 11**: idempotence for retried messages; message brokers compared in depth.
