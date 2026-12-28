# RAG Series Step 8 — Access Control and Safety (New Parts)

Guardrails, permission boundaries and injection basics are already
taught in the core path (Core Module 3 lesson 14, Module 7 lesson 12,
Module 9 lessons 7 and 14, Module 10 lesson 11). This step references
them and builds only what is new for RAG: permission-aware retrieval
end to end, tenant-isolation tests, chunk-level audit logs,
personal-data redaction in the index, safe refusal without leaking
existence, and a RAG red-team suite.

## Start here

1. `lessons/00-start-here-reference-map.md` — which core lessons to reuse.
2. Six new lessons: permission-aware retrieval, tenant isolation,
   audit logs, redaction, safe refusal, red-teaming.

## Build

A dependency-free permission-aware retriever over synthetic
multi-tenant chunks: chunk-level ACLs (tenant, groups, named users)
enforced before ranking, redaction at index time, chunk-level audit
logging with hashed queries, byte-identical safe refusal, injection
flagging with untrusted-document delimiters, and an 18-probe
red-team evaluation.

```bash
python3 -m unittest discover -s tests -v   # 23 tests
python3 src/evaluate.py                    # writes outputs/metrics.json
```

## Measured results (synthetic)

9 chunks, 2 tenants, 5 users, 18 probes (allowed, group, user-ACL,
cross-tenant, injection, no-answer, redaction): **leakage count 0**,
allowed top-1 hit rate 1.0, refusal identical for forbidden and
missing topics, 0 raw sensitive values stored in the index, redaction
precision/recall/F1 all 1.0 on 11 labelled texts with hard negatives,
audit completeness 1.0 (36 entries for 36 searches). See
`outputs/metrics.json` for the run's exact numbers.

## Honest limits

- Keyword scoring only; this step measures access rules, not ranking
  quality (Steps 5-6).
- Regex redaction catches shaped values (emails, phones, cards,
  key-like strings); it cannot catch a name, address or salary in
  plain prose.
- Audit timestamps are a logical clock and entries live in memory;
  production needs real time and append-only storage.
- Injection detection is pattern-based and will miss novel phrasings;
  delimiting plus never quoting flagged sentences is defence in
  depth, not a proof.
- A zero leakage count covers the probes written, not all attacks.
