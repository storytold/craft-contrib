# Craft IDs

Craft IDs are the prefixed strings we use for database primary keys, foreign keys, and API resource IDs.

![A lowercase Craft ID with user_ as its prefix, followed by optional cluster code 3, a 10-character timestamp and 16 characters of randomness.](assets/craft-id.svg)

## Anatomy of a Craft ID

| Part | In the diagram | Purpose |
| --- | --- | --- |
| Resource prefix | `user_` | Tells a person reading the ID that it refers to a user. The final underscore marks where the alphanumeric body begins, even for a multiword prefix such as `render_job_`. |
| App special data (optional) | `3` | With active-active writes, `3` can identify the cluster that accepted the write. The issuer can look up the record there before it has replicated elsewhere, avoiding a false “not found.” Other uses include identifying a data center or shard. |
| Timestamp | `01jgfjjz3v` | Records the millisecond the issuer minted this example. IDs from the same cluster sort by this timestamp. |
| Randomness | `fvjc7v0b9vhvkzbp` | Gives IDs minted in the same millisecond independent values. With enough random bits, separate workers can issue IDs with low collision risk without coordinating a counter. |

## Some examples

| Full ID | Timestamp layout | Body alphabet |
| --- | --- | --- |
| `user_301jgfjjz3vfvjc7v0b9vhvkzbp` | ULID with cluster code `3` | Crockford lower |
| `proj_01jgfjjz3ywwy04eheht8396xm` | ULID | Crockford lower |
| `file_01JGFJJZ3Z7EE3B3SPY2HHPTPK` | ULID | Crockford upper |
| `team_02ygPqz7Z9WQVHZQuPXljv` | ULID | Base62 |
| `job_2g13f22yhjcg483tzbnq28231hc5mh2z` | KSUID | Crockford lower |
| `evt_2g13f2xg9w02pvdzyk8ngz8cvjwnr6y9` | KSUID | Crockford lower |
| `render_job_2G13F2C8E9RD1JY5C2QKBW9JDNAYKPYW` | KSUID | Crockford upper |
| `batch_2r0IYALlkmjtAW93YFMaPqyCW2J` | KSUID | Base62 |

## Why the format works

- **Easily spot IDs in log lines.** In an ArtCraft generation trace, `jinf_` identifies the inference job and `m_` identifies its output media file. You know what these are in raw logs, and either value still carries that clue when pasted into a ticket. These are human-/SRE-first IDs.
- **Filter.** An operator can search for `render_job_` to find render jobs. It makes it easy to tail logs for certain events or entities, and you couldn't do that easily with a numeric ID.
- **Redact.** It's easy to set redaction rules for `secret_key_` in various systems.
- **Copy the whole ID.** In browsers and terminals on Windows, macOS and Linux, a double-click on a Craft ID typically highlights the whole string, ready to copy. Ordinary word selection keeps letters, digits and underscores together. A dash often creates a word boundary and leaves only part of the ID highlighted. For example, try to use a single or double click to highlight craft ID `user_301jgfjjz3vfvjc7v0b9vhvkzbp` vs. UUID `a67dc480-93fe-4b21-8db5-e9caf701263d`.
- **Group database keys by time.** Within the same prefix, alphabet and fixed-width layout, bytewise ordering groups IDs by app special data (when present), then by clock tick. IDs issued in the same tick can appear in any order. Use an explicit time field for queries that span formats.
- **Catch a swapped argument.** If a request contains a `user_` value in its `project_id` field, someone reviewing the payload can spot the likely mistake before opening the database. [Stripe’s object ID design](https://dev.to/4thzoa/designing-apis-for-humans-object-ids-3o5a)
- **Look up several resource types through one field.** A support tool can accept a single pasted ID. The issuing service can use its registry to find the right table, sparing the operator a type picker and the database a search across tables. **Reserve prefix-based routing for the issuer’s internal tools.** API callers, non-owning services, and application code must always treat IDs as opaque and never route by prefix. The issuer may change the prefix, length, encoding, or other internal details of any ID format. [Stripe’s object ID design](https://dev.to/4thzoa/designing-apis-for-humans-object-ids-3o5a)
- **Issue IDs independently in each region.** A worker can assign a job ID before its first database write. With sufficient randomness, workers in two regions can do this with low collision risk and no round trip to a shared counter. The issuer can also assign each region a distinct app special data code (for example, `3` and `4`) so IDs from different regions stay distinct even if their timestamps and random bits match. [Clerk’s ID generator](https://clerk.com/blog/generating-sortable-stripe-like-ids-with-segment-ksuids)
- **Keep counts and neighboring IDs private.** A random suffix makes another valid ID hard to guess. Two public order IDs also reveal no sequence-number gap from which to estimate sales between orders. Each lookup still needs an authorization check. [Clerk’s rationale](https://clerk.com/blog/generating-sortable-stripe-like-ids-with-segment-ksuids)
- **Use an ID directly in a URL.** ASCII letters, digits and underscores fit in a URL path segment without escaping. The same string can travel from a database key to an API link and back. [KSUID text representation](https://github.com/segmentio/ksuid)
- **Read an ID over the phone.** With a single-case Crockford body, support staff can dictate a reference without calling out capitals or distinguishing the letter O from the digit zero. [Crockford’s design goals](https://www.crockford.com/base32.html)

## Always treat as opaque

**API callers must treat every ID and token as an opaque, case-sensitive string.** Store and pass the whole value verbatim. Its prefix, format and length may change for newly issued values.

Pass `user_id` straight to the users endpoint, even when its prefix is unfamiliar. Never validate, route or authorize a request based on an ID or token prefix. Read resource type and creation time from the API's documented fields. Describe IDs as opaque strings in SDKs and schemas, and use variable-length storage so longer values round-trip intact.

## Choosing a format for new IDs

1. **Register the prefix.** Keep a registry per app. Across apps, `user_` is reserved for users. Record the resource, layouts and alphabet, and keep retired prefixes reserved. [ArtCraft prefix registry](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/prefixes.rs)
2. **Choose time resolution and entropy.** ULID provides milliseconds and 80 random bits. KSUID provides seconds and 128 random bits. As issuance grows, a service may adopt a custom layout with more randomness. The prefix adds length but contributes no entropy. Craft sets no universal body or total ID length.
3. **Choose the alphabet.** Prefer to use mixed-case Base62 for most uses. Prefer Crockford Base32 when people may need to say an ID aloud, especially when support staff read one to a customer over the phone. Its alphabet avoids lookalikes such as `O` and `0`, and choosing one case means nobody has to call out capital letters. Mixed-case Base62 produces a shorter body and contains more information. Regardless of the choice, always preserve case in storage and indexes, since `A` and `a` represent different Base62 digits, and we may need to loosen the requirements on certain Base32 IDs in the future if dealing with scaling issues.

**Optional app special data.** When a service needs it, place a short code immediately after the prefix and before the encoded timestamp and randomness. One character from the registered alphabet usually suffices. Use more when the application needs more values, and record the width and meaning in the issuer’s registry. In the diagram, `3` identifies the cluster that accepted a distributed write. An issuer could also use a code for a data center or another internal routing decision. Callers treat the whole ID as opaque.

A separate code preserves the timestamp precision and random bits. A custom layout can instead reserve bits within either field. For example, taking 4 of 80 random bits for a cluster leaves 76 random bits per cluster per tick. Taking timestamp bits can reduce precision or range and affect sort order.

### Characters for newly issued IDs

| Part | Rule |
| --- | --- |
| Prefix | Start with a lowercase ASCII letter. Use lowercase ASCII letters and digits, with optional underscores between words. End with one underscore, as in `user_` or `render_job_`. |
| Body | Use only ASCII letters and digits from the registered alphabet. Underscores belong exclusively to the prefix. |
| Whole ID | Reject dashes, periods, spaces and all other punctuation except the prefix underscores. |

If the issuing service parses its own IDs, split at the **last underscore** and validate against the formats that service has issued. Before switching generators, make sure stored IDs and links still resolve alongside newly issued IDs.

### Standard body formats

The widths below cover the encoded timestamp and randomness. The prefix and any app special data add to the full ID length.

| Binary layout | Timestamp field | Crockford Base32 body | Base62 body |
| --- | --- | --- | --- |
| [ULID](https://github.com/ulid/spec) · 128 bits | 48-bit Unix milliseconds | 26 characters | 22 characters |
| [KSUID](https://github.com/segmentio/ksuid) · 160 bits | 32-bit seconds since Unix second 1,400,000,000 | 32 characters | 27 characters |

Place the timestamp before the cryptographically generated random bits. Encode the complete value as a big-endian unsigned integer and left-pad with `0` to the listed width. Standard ULID text uses Crockford Base32. Standard KSUID text uses Base62. The other two pairings are Craft encodings of the same binary layouts.

Crockford digits in value order are `0123456789abcdefghjkmnpqrstvwxyz`, or their uppercase equivalents. Base62 digits in value order are `0–9`, then `A–Z`, then `a–z`. [Crockford alphabet](https://www.crockford.com/base32.html) · [KSUID Base62 alphabet](https://github.com/segmentio/ksuid/blob/master/base62.go)

Existing formats keep their original parser. For example, ArtCraft's `MediaFileToken` uses 32 characters for the entire ID, including its `m_` prefix. [MediaFileToken](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/tokens/media_files.rs)

## Further reading

- Why a type prefix helps someone reading a log or API response. [Designing APIs for humans: Object IDs](https://dev.to/4thzoa/designing-apis-for-humans-object-ids-3o5a)
- How Clerk pairs a Stripe-style prefix with a sortable body. [Generating sortable Stripe-like IDs with Segment's KSUIDs](https://clerk.com/blog/generating-sortable-stripe-like-ids-with-segment-ksuids)
- How timestamp precision, randomness and encoded length differ. [KSUID vs ULID](https://ksuid.net/compare/ksuid-vs-ulid)
- Binary layouts and standard text representations. [ULID specification](https://github.com/ulid/spec) · [Segment's KSUID reference implementation](https://github.com/segmentio/ksuid)
- Digit alphabets and their ordering. [Crockford Base32](https://www.crockford.com/base32.html) · [KSUID Base62 encoder](https://github.com/segmentio/ksuid/blob/master/base62.go)
- How ArtCraft assigns prefixes and generates typed IDs. [Prefix registry](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/prefixes.rs) · [MediaFileToken](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/tokens/media_files.rs) · [Token generator](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/macros/impl_crockford_generator.rs)
