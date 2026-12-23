# Measurements

One heavy user's own chats, at list prices. They answer what the defaults should be, not what your bill will be.

## What's proven

- **A compaction window saves money.** In the replay, 400k costs 23 % less than no limit (1M)
  ([The compaction window](compaction-window.md)).
- **300k saves nothing over 400k.** The replay said 9 %; real use says 0.7 %, within the noise, with 2.2 times as many
  automatic compactions ([Why 400k and not 300k](compaction-window.md#why-400k-and-not-300k)).
- **Smart up to High costs more than staying on Medium**: 24.8 % more, see the next section.
- **Compacting or handing off a cold chat saves money.** That follows from the prices
  ([the cost table](how-it-works.md#what-each-costs)).

## Smart against staying on Medium

From 19 November to 15 December 2026 a random share of messages skipped Smart and ran at the effort set in the app,
Medium. Smart ran as shipped then: lean Balanced, Low to High.

| Messages Haiku 5.5 judged | Smart / control | Cost with Smart, against Medium | 95 % range |
| --- | --- | --- | --- |
| **all** | 1,055 / 410 | **+24.8 %** | +9.4 to +41.3 % |
| High | 564 / 211 | +30.1 % | above zero |
| Medium | | +8.1 % | includes zero: both sides ran at Medium, so this is noise |
| Low | 125 / 57 | −17.3 % | includes zero |

**Why.** Balanced leaned to High: Smart ran 565 messages at High, 365 at Medium and only 125 at Low. High costs about 30 % more
than Medium on the same kind of message, and the messages judged Low are the small ones: together 5.4 % of the cost. Even
a 17 % saving on them is about 1 % of the bill.

**Against High instead of Medium** Smart came out 11.2 % cheaper (269 / 115 messages), but that is not significant.

**What follows.** Smart is off by default, and Medium in the app is the recommendation. Once on, it stays between Low and
Medium and leans *Cheaper*, so it can only go down from Medium. In this data that is worth about 1 %.

**What the lean does.** The 75 judge cases, run on 15 December 2026 with Haiku 5.5 (73 gave a sureness):

| Lean, with Max at Medium | Cases at Low |
| --- | --- |
| Balanced | 25 of 73 |
| **Cheaper (default)** | 30 of 73 |
| Cheapest | 42 of 73 |

Cheaper moves 5 of the 17 cases judged Medium. For two of them the labels accept Low, for three they ask for Medium or
more. So it saves a little more and is a little more often too low. Cheapest moves all 17. These are test cases, not
a real mix of messages.

**Not measured.**

- Low to Medium with the lean *Cheaper*. The log did not hold how sure Haiku was of its pick, so the real share of
  messages the lean moves is open. From 1.1.0 on it is logged.
- The quality of the answers. The signal for it (the user asks for the same thing again) was too rare to use.
- Haiku's own time: about 1.7 seconds per message (median) before Claude starts.

## An effort change keeps the prompt cache

Smart only runs on models where the effort can change between messages without losing the prompt cache. Measured on
21 November 2026 with Claude Code 2.1.330 on Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.2,
and on 23 December 2026 with 2.1.357 on Opus 5.6 and Sonnet 5.6: after an effort change, 99
to 100 % of the chat is still read from the cache, also across tool calls. On older models (Fable 5.1, Opus 5 and
earlier) a change rereads most of the chat at full price, so Smart pauses there.

`tools/effort-cache-probe` repeats the measurement for a new model.

## Stats

`/smarttokensaver stats` sums up this chat: how many messages ran at each effort, the average weighted tokens per
level, and the shares of cache reads, cache writes and output.

Tokens are weighted by price, relative to one input token:

| Kind | Weight |
| --- | --- |
| Input | 1 |
| Cache read | 0.05 |
| Cache write, 5-minute | 1.25 |
| Cache write, 1-hour | 2 |
| Output | 5 |

Claude Code writes its cache for one hour, so a write Claude Code does not split by lifetime counts as a 1-hour write.
The weights are the price ratios of Opus and Sonnet 5.6 and 5.5. Fable 5.2 reads its cache cheaper (2.5 % of input),
models before 5.5 dearer (10 %), so there the cache share is a little off. A message the judge gave no verdict for is
counted at the effort it ran on. The figures are a comparison between levels in one chat, not a bill.

## The judge benchmark

`bench/` holds the cases and scripts the judge is checked against (`bench/judge-cases.json`, `bench/RESULTS.md`).
`/smarttokensaver bench` runs the judge cases from inside a chat and saves a report.

## Measurement for maintainers

In a checkout with the opt-in file, *Measurement* logs each judged message and compaction locally and runs a share of
messages at Claude Code's own effort (the control arm), so Smart's saving can be measured. `tools/ab-report.mjs` reads
the log. It compares Smart with the app's effort, so it needs Smart switched on. See [README, For maintainers](../README.md#for-maintainers).
