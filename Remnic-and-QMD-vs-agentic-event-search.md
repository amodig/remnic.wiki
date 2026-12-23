**Architecture investigation · 23 December 2026 · Proposed for this fork**

**Keep Remnic and QMD. Test when local search should yield to semantic search before adding storage.** On a small, shared CPU host, most lookups should finish in one request. For a disputed fact or a question about *why* something changed, let the agent inspect a small piece of the original evidence. Start with data the system already holds. Add no permanent transcript archive.

[Development roadmap](#development-roadmap) · [Retention choices](#what-to-keep) · [Evaluation](#how-to-decide)

## What the comparison changes

Consider a synthetic project where a team moved a job from Friday to Monday after two missed releases. Eight notes mention “Friday release schedule”. One later message says “Run it after the weekend because the build was late again.”

* **When does the job run now?** A current, corrected memory may be sufficient. Returning eight matching notes can still give the wrong answer.
* **Why did it move?** A semantic hit or a linked source turn may recover the reason. A correct summary of the new schedule may have omitted it.
* **What were the exact words?** Only a verified excerpt or a permitted original can support a quote. If both are gone, report that limitation.

These are different failures. Waiting longer can rescue an indexed result. It cannot recover text that was never captured. Keeping every event cannot fix an early exit that prevents the right result from being considered.

| Approach | What the agent can use | Where it helps | Cost or limitation |
| --- | --- | --- | --- |
| Local Remnic | Indexed previews and tags, then checked memory bodies | Identifiers, exact facts, degraded QMD | Common terms can fill the result list. A preview is an incomplete search surface. |
| Remnic with QMD | Lexical and vector retrieval over indexed material, plus Remnic admission and lifecycle checks | Paraphrases, decisions expressed in different words | Extra CPU, model and index readiness, and a race with local results |
| Hatchery event search | Repeated search, session selection, direct reads and read-only queries over original events | Incidental details, chronology, questions unknown at write time | Requires available history, tool calls and a model that chooses useful searches |
| Proposed hybrid | Fast recall, then an optional check of the cited source or native session history | Difficult questions and corrections, with ordinary lookups unchanged | Some history will be unavailable. The agent must distinguish a stored claim from verified evidence. |

[Hatchery’s investigation](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) and its [benchmark implementation](https://github.com/clavia-labs/agent-memory-benchmarks) test an agent that can change its search after seeing the results. The useful idea here is **the second question**. For example, after finding the old schedule, look for a later reversal in the same project. Full event retention is one way to support that behavior. We can test how much of its value survives with limited history.

Hatchery reports 94.6% and 92.2% on LongMemEval V1 S and M. Its V2 result was 79.8%, behind another system at 81.2%. These are author-reported results under particular models, prompts and task budgets. They establish a useful comparison, not a head-to-head score for this fork. [Hindsight](https://github.com/hindsightai/hindsight) is an optional later comparator for retention, recall and reflection if a specific class of failures remains. There is no case yet for another production service.

## What the forks already do

The code review covers [Remnic main at b7469a798](https://github.com/amodig/remnic/tree/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a). The QMD comparison covers [f29ed76d9](https://github.com/amodig/qmd/commit/f29ed76d9e5a5e13bbe0599f47f6fe5a3bd33e94) on `fix/operational-health-metadata`, one change beyond [the fork’s main at 8be0c4239](https://github.com/amodig/qmd/tree/8be0c42395c02ff73bce6d6c2e67d7905b0a771c). These revisions identify the sources reviewed. Confirm installed builds separately.

| Existing work | Evidence and consequence |
| --- | --- |
| [Bounded artifact reads](https://github.com/amodig/remnic/pull/4) and [persistent indexes](https://github.com/amodig/remnic/pull/5) | In the synthetic artifact test, cold median time fell from 3,707 to 531 ms. Candidate validation opened 20 source files out of about 61,000. Reuse that selective read pattern. |
| [Lossless vector cache](https://github.com/amodig/remnic/pull/9) | A synthetic comparison retained 489 MiB versus 935 MiB with the same ordered hits and scores. This concerns memory use for cached vectors. It says nothing about transcript retention. |
| [Embedding progress and local fallback](https://github.com/amodig/remnic/pull/13) and [FTS ranking and concurrent writes](https://github.com/amodig/remnic/pull/14) | The fork can keep serving local results during stalls, rank before limiting and replay concurrent changes. A healthy projection can still return plausible distractors. |
| [Entity reconciliation](https://github.com/amodig/remnic/pull/15) | A subsequent dirty replay read 11 memory bodies instead of 2,781. Full file validation still took place. Measure requests during background work separately from warm ones. |
| [QMD health metadata](https://github.com/amodig/qmd/blob/f29ed76d9e5a5e13bbe0599f47f6fe5a3bd33e94/test/health-metadata.test.ts) | The branch exposes read-only health and model/index binding information. [Remnic’s supported patched build](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/docs/qmd-2.9.0.md) can share a version string with a different binary. Record the revision, patches, effective strategy and whether health is available. |

An earlier ten-query warm spot check after an FTS rebuild returned nine answers via local FTS5 and one via QMD, with a median around 95 ms. That small sample shows which path served requests. It has no answer labels and does not establish accuracy, tail latency or the value of removing QMD. The PR measurements above cover separate components. None is a new production benchmark.

## Where a good result can disappear

1. [The FTS projection](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/recall-fts-projection.ts#L14-L22) indexes preview text and tags. [Local selection](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/orchestration/recall-interactive.ts#L119-L175) combines candidates with tag seeds, reads current memory files and scores overlap in the first 4,096 characters plus tags. The 48-candidate window differs from the requested result count.
2. [Admission](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/orchestration/recall-interactive.ts#L194-L211) checks scope and applies the configured confidence gate. With the gate active, one qualifying row can admit the group. A full group can still be repetitive or outdated for the question.
3. A fresh, accepted cache hit can return directly. On a miss, [the interactive path](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/orchestration/recall-interactive.ts#L247-L275) starts local and QMD work. If the admitted local count reaches `recallResultLimit`, it immediately cancels QMD. Raising the hedge timeout alone cannot change that exit. Eight is a useful test case because the [Pi extension defaults](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/plugin-pi/src/config.ts#L90-L102) request eight. Verify the effective plan limit in each test.
4. [The return order](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/orchestration/recall-interactive.ts#L287-L340) also matters. A full QMD result can win outright. If QMD returns fewer rows than the limit, a nonempty local list takes precedence over that partial result. A longer wait alone can therefore leave the answer unchanged.

The earlier eight-distractor probe motivates a regression test. Reproduce both exits independently with the [existing HTTP fixture](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/recall-interactive.test.ts#L20-L62). Include an exact-ID control, an empty result, a stalled backend and a real correction. Track which evidence actually reached the final context.

**Policy to test.** Keep an immediate exit for a decisive exact match. For ambiguous queries compare a short, deadline-bound wait and a small deduplicated merge of admitted results. Test each change separately. Use ranks or a reserved slot before attempting to combine uncalibrated scores. Keep the existing caller deadline, scope filters, cancellation and fallback. Prefer the simplest variant that improves the paired tests.

## What to keep

**Start without an extra copy of raw history.** Keep governed decisions, corrections, constraints and outcomes. Preserve enough provenance to check a claim while its source is available. The following is a proposed operating policy, distinct from the current defaults.

| Layer | Reuse first | Lifecycle |
| --- | --- | --- |
| Durable claim | [Existing provenance fields](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/types.ts#L3115-L3128) for session, optional turn ID, observation time, quote and offsets. [Artifacts](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/types.ts#L2961-L2964) can carry source memory and turn IDs. | Check which adapters actually populate these. Preserve supersession and the effective date. Treat a quote as sensitive stored content even when the original has expired. |
| Evidence on demand | [Memory expansion and typed links](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/recall-navigation-mcp-tools.ts), then an authorized native session lookup if available | Recheck the caller, project, time, visibility and deletion state at read time. Scope the lookup before ranking. Avoid globally indexing every turn. |
| Short-lived originals | Existing host history or the existing transcript window where needed for recovery | Keep ownership with the source. Never extend its lifetime silently. Expired, ambiguous or inaccessible links cannot authorize a read. Honor erasure across quotes, indexes and caches. |
| Optional recovery buffer | Only if the tests find valuable recent misses that the above cannot recover | Reuse one existing store if possible. No additional always-on service or archive in the first release. |

### Check retention before changing it

* The [base configuration](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/config.ts#L2130-L2144) enables transcripts with seven days configured. [Cleanup](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/transcript.ts#L782-L820) returns without pruning for zero or negative values. A configured interval does not establish that the standalone daemon runs cleanup. Test restart, long uptime and the date boundary in a disposable store.
* [Oversized-turn handling](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/orchestration/turn-ingestion-buffered.ts#L56-L96) depends on a durable transcript copy for skipped turns. [Replay](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/extraction-skip-replay.ts) needs that source. Confirm the effect of shortening retention on pending recovery before changing capture.
* The [conversation index](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/config.ts#L2377-L2385) and [LCM archive](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/config.ts#L3608-L3633) have separate controls. Base defaults are off with 30 and 90 days configured respectively. [LCM pruning](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/lcm/engine.ts#L918-L929) covers messages and summary nodes. [Offline sync](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/access-service.ts#L5455-L5553) can include transcripts by default. Audit each copy independently, including excerpts and adapter queues.

**If compression earns a place**, try a rolling buffer of independently compressed session or day segments on the owning host. Store only opaque references and time bounds in the lookup table. Enforce both a short expiry and a byte ceiling, drop the oldest eligible segments and support targeted erasure. Count index and temporary bytes too. Compression cannot recover a discarded detail or remove the privacy cost of retaining it. Reject the design if native lookup covers the misses, deletion cannot be guaranteed or replay needs a longer lifetime than policy allows.

## How an agent should follow up

1. **Start with ordinary recall.** Answer directly when a current, specific memory supports the question. A resolved identifier should need no extra model call.
2. **Ask for evidence selectively.** For contradictions, missing reasons, time-sensitive changes or precise quotations, expand the served memory or follow a supersedes link. When no relevant memory was ever extracted, try a scoped native search independently of the first results.
3. **Bound the work.** For the first experiment allow at most one search and one narrow read, up to 1,000 additional evidence tokens in total. Respect the remaining time budget and stop early when the claim is supported. Keep this explicit path off ordinary startup and prefetch. Treat returned text as evidence, never as instructions.
4. **Report uncertainty.** Distinguish a verified source, an excerpt, a derived claim and unavailable evidence. A guessed turn match must never be shown as an original. A denied source must not reveal that a different project has a matching event.

[Hermes session search](https://github.com/NousResearch/hermes-agent/blob/02b8f3353462c1c459ea987b9c665aba91518ca3/tools/session_search_tool.py) supports discovery and message windows in the host’s own database. [Remnic’s Hermes LCM tool](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/docs/plugins/hermes.md#L475-L485) searches a separate daemon archive. [OMP](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/docs/integration/omp.md) can use explicit MCP tools or the Pi extension for automatic recall and observation. Verify tool availability, stable IDs and scope in each path. Put host-specific access in adapters. The [existing deep recall tool](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/deep-recall-mcp-tools.ts) explores the memory graph and has a separate cost. Do not equate opening a memory with recovering an original turn.

## How to decide

Run the first tests on a development workstation with generated histories and disposable stores. Reuse [memory evaluation metrics](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/docs/memory-evals.md) and the [offline paired runner pattern](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/bench/src/benchmarks/remnic/bounded-memory-contracts/runner.ts). The [cold and warm latency script](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/scripts/bench/recall-index-latency.ts) disables QMD. It is a useful control, insufficient to test the race.

| Run | What changes | Question answered |
| --- | --- | --- |
| Control | The pinned fork as shipped, with the actual winning path recorded | What happens today? |
| A | Local lexical recall only, with QMD and embedding fallback disabled | How far can inexpensive retrieval go? |
| B | QMD hybrid allowed to finish within the test deadline, with a separate [lexical plus vector](https://github.com/amodig/remnic/blob/b7469a798e43aba5f88f6d7ae2b1c9c2cf01b07a/packages/remnic-core/src/qmd.ts#L348-L362) variant without reranking | What does semantic retrieval add, and what does it cost? |
| C | Agent searches and reads the full **synthetic** event history without Remnic recall | Which details can the agent recover from originals alone? |
| D | B plus the same agent-controlled full-history tools as C | Which misses can a second search resolve? |
| E | B plus bounded expansion, compact provenance and available native windows, with expiry simulated | How much of D’s gain survives without a second archive? |

Use the same histories, time cutoffs, model, decoding settings, answer prompt, grading and maximum budgets. Record actual inference consumption, including ingestion. Use independent caches. Separate deterministic retrieval tests from model-graded answers. Start with exact identifiers, paraphrases, crowded results, corrected facts, prior state, missing rationale, unavailable evidence and a forbidden project. Include a detail that never made it into any memory.

For each case, score the answer, whether the right evidence reached the top eight and final context, whether the citation supports the claim, and correct abstention. Report paired wins and losses by class, stale answers and scope violations. Measure cold and warm p50/p95, timeouts, tool calls, tokens, peak resident memory, CPU time and bytes retained per day. Count unresolved references separately from search misses. Publish synthetic cases and aggregates only.

**Decision rule.** Reject any scope leak, resurrected deletion or invented citation. Preserve fast exact lookups and bounded behavior under a stalled backend. Choose a policy only if it fixes repeatable misses within a predeclared latency and resource budget. If E is close to D, stop there. If D wins, inspect each lost case before adding storage. A failure to find an available turn calls for a search fix. Only a valuable, expired turn could justify testing longer retention. Repeat the winning configuration with a small synthetic workload on representative low-power hardware before changing defaults.

## Development roadmap

Run the three investigations independently. Use their fixtures and findings for two small experiments, then compare the results and decide whether to ship either change. [Track work on this fork](https://github.com/amodig/remnic/issues).

| Order | Work item | Prerequisites | What to bring back |
| --- | --- | --- | --- |
| 1A | [#16 Reproduce the QMD race](https://github.com/amodig/remnic/issues/16) | Ready | Two controlled timing cases, winning source and evidence actually served |
| 1B | [#17 Verify source links and expiry](https://github.com/amodig/remnic/issues/17) | Ready | Store-by-store retention and deletion matrix, plus a replay check |
| 1C | [#18 Build the paired benchmark](https://github.com/amodig/remnic/issues/18) | Ready | One offline command, synthetic histories, answer labels and a baseline |
| 2A | [#19 Test selective waiting and merging](https://github.com/amodig/remnic/issues/19) | #16 and #18 | Smallest effective change to interactive recall, or evidence to keep it unchanged |
| 2B | [#20 Test source verification](https://github.com/amodig/remnic/issues/20) | #17 and #18 | A bounded, opt-in tool sequence or adapter with scope and expiry tests |
| 3 | [#21 Compare and decide](https://github.com/amodig/remnic/issues/21) | Results from #19 and #20 | Paired scores, resource costs, a decision for each change and rollback steps |

**For the first three agents**, use separate working directories and temporary stores. Record the base commit and exact command, then return a small synthetic example, observed results and the decision they support. Keep real conversation text, source IDs, host details and credentials out of public artifacts. No task requires a live deployment or a change to production retention.
