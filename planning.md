# TakeMeter — Planning / Spec

> **One-paragraph description.** TakeMeter classifies comments in **r/leagueoflegends**
> by the *kind of take* they are: `analysis` (a claim backed by checkable evidence),
> `hot_take` (a confident opinion with no support), or `reaction` (an emotional response
> to a moment). The distinction matters to this community because the sub constantly
> argues about whether a balance opinion is *earned* — "champ X is broken" lands very
> differently when it cites a winrate and a patch note than when it's just shouted — and
> sorting genuine analysis from noise is exactly the judgment readers are making by hand
> every day.

The polished public write-up lives in [README.md](README.md). This file is the working
spec and decision log.

---

## 1. Community

**Choice: r/leagueoflegends** (~7M+ subscribers, one of the largest game subs).

Why it's a good fit for a discourse-quality classifier:
- **Varied quality is intrinsic, not incidental.** The same subreddit hosts data-driven
  balance breakdowns *and* pure capslock hype within the same hour, because different
  thread types pull different registers: patch/balance discussion invites argument,
  esports post-match threads invite emotion, daily threads are a grab bag.
- **The distinction is native to the community.** Members already police "is this real
  analysis or just a hot take?" — so the labels track a judgment people actually make,
  which makes annotation defensible rather than arbitrary.
- **Volume + text-heavy.** Easy to find clean examples of every class; comments are full
  sentences, not just emotes.

## 2. Labels

Three labels. Full definitions and the ordered boundary rules are the annotation
contract in [label_guide.md](label_guide.md); summarized here with examples.

### `analysis`
*A comment that makes a claim and supports it with at least one specific, verifiable
fact (a stat, patch number, named pro game/play, or item/ability interaction) that the
claim actually depends on.*
- "Yone's W shield got +20 base on 14.x and scales 0.45 AP, so he now out-trades most
  bruisers in the pre-6 window — that's why his jungle winrate jumped."
- "GenG lost because they drafted no frontline; Chovy's Azir had to peel instead of
  carry, and you can see it in the 0 objectives they took after 20 min."

### `hot_take`
*A bold, confident opinion stated without supporting evidence — it asserts a judgment
rather than arguing for it.* (Correctness is irrelevant; the lack of support is the point.)
- "Yone is the most broken champion in the game right now and it's not close."
- "Faker is washed, hard-disagree with anyone still calling him top 3."

### `reaction`
*An immediate emotional response to a specific event, with little or no argument — the
comment expresses a feeling in the moment.*
- "GENG WORLDS RUN LET'S GOOOO I'm actually shaking."
- "Bro that baron steal just took ten years off my life, I can't watch this."

## 3. Hardest edge case

**The genuinely ambiguous case is the "stat-flavored hot take": a confident judgment
that *mentions* a number or reference but doesn't actually use it as support.**

> "He's literally 100% winrate broken, perma-ban him."

It looks like `analysis` (there's a "stat") but the number is rhetorical hyperbole, not
load-bearing evidence — the claim doesn't rest on it.

**Handling rule (added to the guide):** the evidence must be both *checkable* **and**
*load-bearing*. Test: if you delete the cited fact, does the argument collapse? If the
claim stands unchanged without it, the fact is decorative → `hot_take`. Only when the
claim genuinely depends on a verifiable fact does it become `analysis`. Every instance
goes in [edge_cases.md](edge_cases.md) with this test shown.

Secondary hard case: **emotional outburst that smuggles in a judgment** ("unwatchable
dogwater team LMFAO") — resolved by rule 3 (primary intent): if it's venting emotion at a
moment, `reaction`; if it's a standalone evaluative claim, `hot_take`.

## 4. Data collection plan

- **Source:** manual curation from r/leagueoflegends (Reddit blocks anonymous scraping
  with HTTP 403; manual collection also gives tighter control over example quality).
- **Sampling by context** so each class is reachable:
  - balance / patch / champion threads → `analysis`, `hot_take`
  - esports **Post-Match Threads** & live game threads → `reaction`
  - daily discussion → mixed
- **Targets:** ~300 labeled rows total, aiming for **~100 per class** (rough balance).
  Hard minimum is 200 per the brief.
- **If a label is underrepresented after 200:** go back to the *context that produces it*
  and collect targeted examples (e.g. short on `analysis` → mine high-effort balance
  posts and r/summonerschool-style breakdowns; short on `reaction` → more post-match
  threads). If a class still lags, I will **not** fabricate posts for training data —
  instead document the imbalance, report **macro-F1** (which weights classes equally),
  and apply **class weights** during fine-tuning. Synthetic posts are used only for label
  *stress-testing* (§8), never added to the dataset.

## 5. Evaluation metrics

Accuracy alone is insufficient because the classes will likely be imbalanced and all
three matter equally — a model that nails `reaction` and `hot_take` but fails `analysis`
could still post high accuracy. So:

- **Macro-F1 (primary).** Averages F1 across classes equally, so minority-class failure
  can't hide behind a dominant class.
- **Per-class precision / recall.** Tells me *where* it breaks. I specifically expect to
  watch `analysis` recall (does it catch real arguments?) and `analysis` precision (does
  it avoid promoting dressed-up hot takes?).
- **Confusion matrix.** To confirm the predicted failure mode — `analysis`↔`hot_take`
  confusion — and to surface anything unexpected.
- **Baselines for context:** majority-class and TF-IDF + Logistic Regression. The
  fine-tuned numbers only mean something relative to these floors.

## 6. Definition of success

Specific, checkable targets:
- **Beats the TF-IDF baseline** on macro-F1 by a clear margin (not within noise).
- **Macro-F1 ≥ 0.70**, with **no single class F1 below 0.60** (so it isn't carried by the
  easy class). I expect `reaction` to be easiest (F1 > 0.80) and the real bar is the
  `analysis`/`hot_take` split.
- **For a real community tool** (e.g. auto-surfacing analytical posts or flagging
  low-effort takes), the deployed-class **precision matters most**: I'd want
  `analysis` precision **≥ 0.75** so that posts it promotes as "analysis" are usually
  genuinely analytical — a noisy promoter erodes trust faster than a slightly
  conservative one.
- **"Good enough" line:** macro-F1 ≥ 0.70 **and** analysis-precision ≥ 0.75 → useful as
  an assistive sorter (human still in the loop). Below that, it's a demo, not a tool.

These are objective: at the end I can read the numbers off `outputs/metrics.json` and say
yes/no to each.

## 7. AI Tool Plan

There's no app code to generate here, so AI assists at three specific points:

1. **Label stress-testing (before annotating).** Give the AI the definitions + the
   stat-flavored-hot-take edge case and ask for 5–10 posts that sit *on* the
   `analysis`/`hot_take` and `hot_take`/`reaction` borders. If I can't classify the
   generated posts cleanly with the current rules, the rules are too loose → tighten the
   guide *before* labeling 300 real examples. (Run this first; log resulting rule changes
   in [edge_cases.md](edge_cases.md).)
2. **Annotation assistance.** I will use AI (Claude) to **pre-suggest** a label + the rule
   it applied as each batch is ingested; I review **100%** and make the final call.
   Tracking/disclosure: every row carries the AI suggestion's reasoning in the `note`
   column, and I'll record the **human↔AI agreement rate** as a quality signal. The AI
   usage section of the README discloses that all rows were AI-pre-labeled then
   human-reviewed.
3. **Failure analysis.** After training, hand the AI the list of misclassified test rows
   (true vs predicted + text) and ask it to cluster the errors — looking specifically for:
   systematic `analysis→hot_take` flips, length effects (short comments mislabeled),
   and **thread-type leakage** (e.g. esports usernames → `reaction`). I then **verify each
   proposed pattern by hand** on the actual examples before it goes in the write-up.

---

## Decisions (quick reference)

| decision | choice | why |
|----------|--------|-----|
| Community | r/leagueoflegends | varied quality discourse; distinction is native to the sub |
| Taxonomy | analysis / hot_take / reaction | maps cleanly onto League; comparable to rubric |
| Fine-tuning | HF `transformers`, DistilBERT, in Colab | small encoder is plenty for ~300 ex; free GPU |
| Collection | manual curation | anonymous scraping is 403'd; better example quality |

## Repo vs Colab split
- **This repo:** data (`data/dataset.csv`), docs (this file, `label_guide.md`,
  `edge_cases.md`, `README.md`), result artifacts in `outputs/`.
- **Colab:** stratified 70/15/15 split, baselines, DistilBERT fine-tune
  (`num_labels=3`, ~5–8 epochs, best-on-val-macro-F1), evaluation. Reads
  `dataset.csv`, exports to `outputs/`.

## Class-balance log — FINAL

| label | count | share |
|-------|------:|------:|
| analysis | 111 | 43% |
| hot_take | 105 | 41% |
| reaction | 42 | 16% |
| **total labeled** | **258** | |

Over the 200 minimum; all three classes present. `reaction` is the minority class.

### Finding: `reaction` is genuinely sparse in r/leagueoflegends text
Across 6 source batches (~1,700 raw rows scraped/pasted, then cleaned + deduped), reactions
clustered almost entirely in **esports post-match and clip threads**, and even there the
register is dominated by **jokes / memes / copypasta** — which our 3-label taxonomy has no
class for, so they were dropped. Discussion/help/balance threads (the bulk of the sub)
produce overwhelmingly `analysis` and `hot_take`. So the imbalance isn't just a collection
shortfall: this community expresses itself more through *wit and argument* than through raw
in-the-moment emotion. **This is a genuine community insight to surface in the writeup, and
the strongest argument for a possible 4th "joke/banter" label in future work.**

### How the imbalance is handled (no fix needed at collection time)
- Can't downsample to perfect balance without dropping under 200 (42×3 = 126).
- Plan was: **stratified 70/15/15 + class weights + macro-F1 selection.** _Actual:_ the class
  weights + macro-F1 code errored in the notebook and were dropped; the committed run used the
  default unweighted loss + accuracy selection, with just +epochs/−batch. `reaction` still rose
  from 0.00 → 0.50 F1 (underfitting, not class weighting, was the real issue). See README.
- Honestly flag the tiny reaction test set (~6 rows) — its per-class F1 will be very noisy.

### Provenance (dedup applied across all batches)
manual paste (10) · scrape-1 239→135 · newdata 6 · lite-scraper 30 · final.csv 55 ·
reactions.csv 22 (reaction-mining; rest was memes/duplicates/saturated classes).

## Baseline reflection & hypothesis (test after fine-tuning)

**Zero-shot LLM baseline (Groq) on the 39-row test set:** acc 0.72, macro-F1 0.70,
0/39 unparseable. Per-class: `analysis` F1 0.88 (P .93/R .82) · `hot_take` F1 0.64
(P .89 / **R .50**) · `reaction` F1 0.57 (**P .40** / R 1.00).

**Where it struggled — the confusion is `hot_take` → `reaction`, not the
`analysis`↔`hot_take` pair I originally predicted.** The model over-predicts `reaction`
(precision .40 → ~9 false positives) while missing half of `hot_take` (recall .50).
`analysis` is clean. The pattern: a confident evaluative claim that is *emotionally phrased*
("Faker is washed, it's not close") reads as emotion to the zero-shot model, so it gets
called `reaction` instead of `hot_take`. The discriminator it can't see is "is there a
durable judgment underneath the emotion?"

**Hypothesis:** fine-tuning will largely fix this. `hot_take` is well-represented in the
training data (105 examples), so the model should learn that confident judgments about
players/champs/meta are `hot_take` regardless of tone → `hot_take` recall and `reaction`
precision both rise. Secondary prediction: once the easy `reaction` over-prediction is
gone, the *residual* confusion shifts back toward `analysis`↔`hot_take` (the genuinely fuzzy
"is the cited fact load-bearing?" boundary). Caveat: `reaction` metrics stay noisy either
way — only ~6 test examples.

**RESULT — directionally right, overall FALSIFIED.** `hot_take` recall rose (.50→.75),
`reaction` precision rose (.40→1.00), and residual confusion did shift to `analysis`↔`hot_take`
— all as predicted. BUT the fine-tune regressed overall (acc .72→.615, macro-F1 .70→.59) and
`reaction` swung to *under*-prediction (recall 1.00→.33). The real story: at ~250 examples a
fine-tuned small encoder loses to the zero-shot LLM. Full writeup in README → Results.

## Known risks
- **Tiny test set** (~45 rows) → noisy per-class metrics; don't overclaim.
- **Single annotator** → labels encode one person's boundary calls; `edge_cases.md` is
  the mitigation.
- **Thread-type leakage** → class correlates with source; probe in failure analysis (§7.3).

## TODO
- [ ] Run AI label stress-test; tighten guide if needed.
- [ ] Collect + label ~300 → `dataset.csv` (track human↔AI agreement).
- [ ] Self-consistency re-label (30 rows).
- [ ] Colab training + eval; export artifacts.
- [ ] Fill class-balance table + results + AI-usage disclosure in README.
