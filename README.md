# TakeMeter 🎮📊

A fine-tuned text classifier that rates discourse quality in **r/leagueoflegends**,
sorting comments into three kinds of take:

| label | what it is |
|-------|-----------|
| `analysis` | A structured argument backed by **specific, verifiable** evidence (stats, patch numbers, named games, mechanics). |
| `hot_take` | A bold, confident opinion stated **without** evidence — asserts rather than argues. |
| `reaction` | An immediate **emotional** response to a specific event. |

Full definitions and the boundary rules used for annotation are in
**[label_guide.md](label_guide.md)**.

## TL;DR
On a 39-row test set, a **zero-shot LLM baseline (0.718 acc / 0.70 macro-F1)** *beat* a
**fine-tuned DistilBERT (0.615 / 0.59)**. The headline result: ~250 hand-labeled examples
aren't enough for a small encoder to out-learn a general LLM. The fine-tuned model defaults to
`hot_take` when uncertain and under-predicts the tiny `reaction` class; the genuinely hard
boundary is `hot_take`↔`reaction` (emotion vs. durable judgment) — the most interesting thing
the data revealed about the label design.

## Demo Video
[Demo Video](https://drive.google.com/file/d/1bxP0vTi7DUDQV45p7NVPxeuXRPNFhaEV/view?usp=sharing)

## Why r/leagueoflegends
The sub's discourse separates cleanly into the three classes by context: balance and
patch threads produce arguments and hot takes; esports post-match threads produce
reactions; daily discussion is a mix. The "is this a real argument or just a take?"
distinction is something the community itself cares about — which makes the labels
defensible rather than arbitrary.

## What's in this repo
This repo holds **data + docs + results**. Model training happens in a separate
**Colab notebook** that reads `data/dataset.csv`.

```
label_guide.md    # taxonomy + boundary rules (the annotation contract)
edge_cases.md     # log of hard labeling calls + discard tally
planning.md       # decisions and working notes
data/
  dataset.csv       # FINAL labeled data: id,text,label,note
outputs/          # evaluation_results.json + confusion_matrix.png (from Colab)
```

## Building the dataset
Posts and comments were collected from r/leagueoflegends (a mix of manual paste and
browser-extension scrapes across six batches), then cleaned, deduped, and labeled per
[label_guide.md](label_guide.md), with tricky calls logged in
[edge_cases.md](edge_cases.md).

**Final dataset: 258 rows.**

| label | count | share |
|-------|------:|------:|
| `analysis` | 111 | 43% |
| `hot_take` | 105 | 41% |
| `reaction` | 42 | 16% |

No class exceeds the 70% imbalance threshold. `reaction` is the minority class because the
reaction register on r/leagueoflegends is small and heavily mixed with jokes/memes (which
the 3-label taxonomy has no slot for) — see the finding in [planning.md](planning.md).

## Model & training (Colab)
Two approaches on the same stratified 70/15/15 split (test = 39 rows):
- **Baseline — zero-shot LLM** (Groq), classifying each test row from a prompt that contains
  the label definitions + one example each (see notebook Section 5).
- **Fine-tuned — `distilbert-base-uncased`** for 3-class sequence classification.

**Hyperparameters (and why they differ from the notebook defaults):** the 3-epoch / batch-16
default underfit badly — all confidences ≈0.40 and `reaction` collapsed to 0.00 recall. **Only
two changes were applied, and they were enough:**

| param | default | used | why |
|-------|--------|------|-----|
| epochs | 3 | **10** | 3 was underfit on ~180 train examples (near-random confidences) |
| batch size | 16 | **8** | more gradient updates help a tiny dataset converge |

Everything else kept at the notebook default: lr `2e-5`, weight decay `0.01`, warmup `50`, and
`metric_for_best_model="accuracy"`. I *also* tried balanced class weights + macro-F1 model
selection, but both raised a runtime error in the notebook and were dropped (see Spec reflection).
The notable result: **epochs + batch size alone** lifted `reaction` from 0.00 → 0.50 F1 and
confidences from ≈0.40 → 0.5–0.98 — so the real culprit was *underfitting*, not the unweighted loss.


## Results
Artifacts: [`outputs/evaluation_results.json`](outputs/evaluation_results.json) ·
[`outputs/confusion_matrix.png`](outputs/confusion_matrix.png).

| model | accuracy | macro-F1 |
|-------|:--------:|:-------:|
| Zero-shot LLM (Groq) | **0.718** | **0.70** |
| Fine-tuned DistilBERT | 0.615 | 0.59 |

**The fine-tune *regressed* −0.10 accuracy (−0.11 macro-F1) versus the zero-shot baseline.**

Per-class F1 (baseline → fine-tuned):

| label | support | baseline F1 | fine-tuned F1 |
|-------|:-------:|:-----------:|:-------------:|
| `analysis` | 17 | 0.88 (P .93 / R .82) | 0.65 (P .71 / R .59) |
| `hot_take` | 16 | 0.64 (P .89 / R .50) | 0.62 (P .52 / R .75) |
| `reaction` | 6 | 0.57 (P .40 / R 1.00) | 0.50 (P 1.00 / R .33) |

### Headline finding: at ~250 examples, a fine-tuned small encoder loses to a zero-shot LLM
The general LLM's pretrained world-knowledge beats what DistilBERT can learn from ~180 tiny,
class-imbalanced examples. This is the central result, and it's an honest one — the fine-tune
is not "broken," it's *data-starved*.

### Hypothesis check (from planning.md)
Pre-training, we predicted fine-tuning would fix the baseline's `hot_take`→`reaction` leak.
**Directionally right, overall wrong:** `hot_take` recall did rise (.50 → .75) and `reaction`
precision did rise (.40 → 1.00), and the residual confusion *did* shift back toward the
`analysis`↔`hot_take` boundary as predicted. But the model swung from *over*-predicting
`reaction` to *under*-predicting it (recall 1.00 → 0.33), and overall accuracy fell — so the
"fine-tuning will largely fix this" claim is **falsified**.

## Confusion matrix — fine-tuned DistilBERT
Rows = true label, columns = predicted. (Reconstructed exactly from the per-class
precision/recall; image in [`outputs/confusion_matrix.png`](outputs/confusion_matrix.png).)

| true ↓ / pred → | analysis | hot_take | reaction | total |
|-----------------|:--------:|:--------:|:--------:|:-----:|
| **analysis**    | **10**   | 7        | 0        | 17 |
| **hot_take**    | 4        | **12**   | 0        | 16 |
| **reaction**    | 0        | 4        | **2**    | 6  |
| **total**       | 14       | 23       | 2        | 39 |

**The matrix tells one clear story: `hot_take` is the attractor.** Of the 15 errors, **11 land
in the `hot_take` column** (7 analysis + 4 reaction). The model predicts `hot_take` 23 times
when only 16 are true — it's the default guess. And the bias is **confident, not hesitant**: on
a live sample (see Sample classifications) the model assigned 0.86–0.98 to its `analysis`/`hot_take`
calls and was *confidently wrong* on a textbook reaction ("GENG WORLDS RUN… I'm shaking" →
hot_take, 0.79), while the one `reaction` it got right scraped by at 0.51. `reaction` is the
mirror image of the attractor: predicted only twice, but never wrongly (precision 1.00). So the
failure isn't symmetric `analysis`↔`hot_take` confusion — it's **a confident over-prediction of
`hot_take` plus near-total suppression of `reaction`.**

## Error analysis (3 wrong predictions)
From the committed model's 15 test errors. All run along two directions — **X → `hot_take`**
(the attractor; 11 of 15) and the smaller **`hot_take` → `analysis`** leak (4) — and all are
*confident*, not coin-flips.

**1. `reaction` → `hot_take` (0.94).** *"I think if I told Reddit before the series that it would
end with a game 5 Zven Jhin masterclass you'd think I had a stroke."* Pure astonishment at a
specific event — no claim at all — yet labeled `hot_take` at 0.94. The model reads the strong
affect ("you'd think I had a stroke") as an *opinion*; it has no signal for "is there a durable
judgment underneath?" (there isn't). This is the `hot_take`↔`reaction` overlap, and the model
lands on the majority side every time (`reaction` recall 0.33).

**2. `analysis` → `hot_take` (0.97).** *"…another thing to consider is that they didn't yet have
the design philosophy of 'every new champ needs to do something completely new'… there were so
fewer champs that it was easier to come up with new things."* A genuinely structured argument —
but its support is *reasoning*, not a number, so the model defaults it to `hot_take` (the largest
error cell). The model equates "evidence" with "has a stat," and calm qualitative analysis has
no stat to latch onto.

**3. `hot_take` → `analysis` (0.96).** *"Rengar might be the single most triggering champion of
all time. You could play against 99 dogshit Rengar players who can't clear their jungle, get
1v1'd four times in the first ten minutes…"* A confident opinion with **zero checkable evidence**
— pure anecdotal hyperbole — but long, detailed, and vividly specific, so the model reads the
*form* as analysis at 0.96. This is the deletion-test failure exactly: delete the "99 players"
anecdote and the claim ("Rengar is the most triggering champ") is unchanged, so the detail is
decorative — but the model can't tell decorative detail from load-bearing evidence.

**The tell — the model tracks *register*, not evidence.** Two `analysis` posts that *do* cite a
source — *"…there are a lot of katarina in high elo, check onetrick.gg"* and *"…M+ katarina mains
on OP.GG, your premise is wrong"* — were both called `hot_take`, because their combative rebuttal
tone reads as opinion. Meanwhile the Rengar take (no source at all) was called `analysis` for
looking calm and detailed. So the boundary the model actually learned is closer to
**combative/emotional vs. calm-expository** — *not* **unsupported vs. evidence-backed**, which is
the distinction the labels are supposed to encode.

**Labeling problem or data problem?** Re-reading the misclassified posts against the same
`label_guide` rules, I'd label them identically today — the annotation is *consistent*, so this
isn't annotation noise. It's a **data/boundary problem**: the
distinctions are pragmatic (does a checkable fact support the claim? is this emotion or a
durable judgment?), and ~180 training rows give the model too few examples to learn that, so it
falls back on surface cues (tone, length).

**What would fix each:**
- `analysis`↔`hot_take`: more `analysis` examples whose evidence is *qualitative/tactical* (no
  numbers) **and** calm-toned `hot_take`s + combative-toned `analysis`, so the model can't use
  register (calm-vs-combative) as a shortcut for the evidence distinction.
- `reaction` suppression: **balanced class weights** (planned but dropped after a notebook error —
  see Spec reflection) are the cheapest untried lever and would likely raise `reaction` recall
  above 0.33; beyond that, far more `reaction` data — though it's genuinely scarce in this
  community's text (see the data finding below).
- Both: a tighter `reaction` vs `hot_take` definition, or accepting that a 4th "joke/banter"
  label is needed to absorb the witty-emotional middle.

### AI-assisted error-pattern review
Per the assignment, I pasted all misclassified examples into an LLM and asked for common
themes, then verified each against the confusion matrix and by re-reading the posts:

| pattern the AI proposed | verified? |
|-------------------------|-----------|
| `hot_take` is an "attractor" the model defaults to | ✅ confirmed — 11/15 errors land in the hot_take column |
| emotional phrasing pushes `reaction` → `hot_take` | ✅ confirmed — test row *"…you'd think I had a stroke"* → `hot_take` 0.94 |
| long, detailed `hot_take`s read as `analysis` | ✅ confirmed — the full Rengar test row (vivid, zero evidence) → `analysis` 0.96 |
| **model keys on tone/register, not evidence** *(found on verification)* | ✅ confirmed — source-citing rebuttals (*"check onetrick.gg"*) → `hot_take`, while an evidence-free vivid narrative → `analysis` |
| **short / low-information posts are misclassified** | ⚠️ **discarded** — short errors go *both* directions (#1 short → hot_take, #15 short → analysis); length alone isn't predictive |
| **sarcasm causes errors** | ⚠️ **discarded** — too few clearly-sarcastic cases to be a robust theme on this set |

The verification step earned its keep twice: it **discarded** "short posts fail" (length isn't
predictive) and it **upgraded** a finding I'd initially under-credited — on a shortened demo
input the model got Rengar right, but the *real, longer* test row is misclassified, which is
what exposed the deeper "register, not evidence" pattern.

## Sample classifications (fine-tuned model)
Five posts run through the fine-tuned model, with predicted label and softmax confidence
(actual model output):

| post (truncated) | true | predicted | conf. | correct? |
|------------------|------|-----------|:----:|:--------:|
| "Kat is 7% pickrate and 15% banrate in master+ on lolalytics this patch" | analysis | analysis | **0.98** | ✓ |
| "Yone is the most broken champ in the game right now and it's not close" | hot_take | hot_take | **0.94** | ✓ |
| "Rengar might be the single most triggering champion of all time…" | hot_take | hot_take | **0.86** | ✓ |
| "Damn, DL was on TSM a decade ago. I'm f*cking ancient." | reaction | reaction | **0.51** | ✓ |
| "GENG WORLDS RUN LETS GOOOO im actually shaking" | reaction | **hot_take** | **0.79** | ✗ |

**Why the correct ones are reasonable:** the `analysis` call (0.98) is right *and* well-founded —
the post names a source (lolalytics) and cites numbers, the exact surface signal that co-occurs
with the intended definition; this is the easy end of the boundary where lexical cues and the
true label agree, which is why `analysis` is the model's strongest class. Note the contrast in
confidence: the model is near-certain on `analysis`/`hot_take` (0.86–0.98) but only scrapes by
on the `reaction` it gets right (0.51) — and is **confidently wrong** (0.79) on the textbook
reaction, which is the failure analyzed above.

## What the model captured vs. what I intended
I designed the labels around a **pragmatic / functional** distinction — *what is this comment
trying to do?* (support a claim with evidence → `analysis`; assert without it → `hot_take`;
emote about a moment → `reaction`). What the model's decision boundary actually captured is
**stylistic surface cues**:
- It **overfit to rhetorical register, not evidence** — calm, detailed, expository phrasing reads
  as `analysis` even with no checkable fact (the Rengar take), while combative or emotional
  phrasing reads as `hot_take` even when a source *is* cited ("check onetrick.gg"). The presence
  of *load-bearing evidence* — the thing the labels actually turn on — is not what it learned.
- It **missed the reasoning structure** the labels are really about — whether a cited fact is
  *load-bearing* (the "deletion test"), which it cannot perform.
- It **largely abandoned `reaction`**, collapsing it into the opinion classes, because at 16%
  of the data the class never accumulated a distinct enough signal.

In short: my labels encode *why* a comment counts as a take; the model learned *what a take
sounds like*. The gap between those two is the project's real lesson.

## Spec reflection
- **Where the spec helped:** the `label_guide`'s ordered boundary rules — especially the
  **"deletion test"** for `analysis` vs `hot_take` (delete the cited fact; if the claim still
  stands, it was decorative → `hot_take`) — kept annotation consistent across 258 rows and six
  batches. It's *because* that boundary was crisp that the error analysis has teeth: I can say
  "the model can't apply the deletion test" precisely because I defined it.
- **Where I diverged:** the spec planned a **TF-IDF + Logistic Regression + majority-class**
  baseline; the notebook instead provided a **zero-shot LLM (Groq)** baseline, so I used that.
  The divergence was lucky — the LLM baseline produced the headline finding (general LLM >
  fine-tune at this scale), which TF-IDF wouldn't have. I also planned ~300 *balanced* rows with
  class weights + macro-F1 selection; I ended at 258 rows (reaction only 16%) and a config of just
  **+epochs / −batch size**, because reactions were genuinely scarce *and* the class-weight +
  macro-F1 code errored in the notebook and was dropped — so the committed run uses the default
  unweighted loss and accuracy-based checkpointing. All documented divergences.

## Where it falls apart (known limitations)
- **Fine-tune < baseline** → the headline result; ~250 examples isn't enough to beat a
  general LLM. More data (esp. `reaction`) is the lever, not more tuning.
- **Tiny test set** → 39 rows, only 6 `reaction`; a one-example flip moves per-class F1 a lot,
  so treat small metric differences as noise.
- **`hot_take`↔`reaction` overlap** → real and persistent across both models (see error #1);
  the strongest argument for a future 4th "joke/banter" label, since much emotional content is
  actually wit, not raw reaction.
- **Single annotator** → labels encode one person's boundary calls; [edge_cases.md](edge_cases.md)
  documents the judgment.
- **Thread-type leakage** → class correlates with source thread, so surface cues (e.g. esports
  names → `reaction`) may stand in for genuine discourse quality.

## AI usage
This project used an LLM (Claude, Opus 4.x) throughout. Specific instances:

1. **Annotation / pre-labeling (disclosed per assignment).** *Directed:* clean the raw
   scrapes and assign one of the three labels to every row using the definitions + boundary
   rules in [planning.md](planning.md)/[label_guide.md](label_guide.md). *Produced:* a labeled
   CSV with per-row reasoning and ~83 flagged borderline cases. *Changed/overrode:* every label
   was reviewed; routine notes were stripped so the `note` column holds only difficult cases;
   the taxonomy and boundary rules are the author's own, not the model's.
2. **Writing the zero-shot classification prompt.** *Directed:* turn my label definitions into
   the Groq baseline system prompt that outputs only the label string. *Produced:* the Section-5
   prompt. *Changed:* added a `hot_take`-vs-`reaction` disambiguation line and kept the label
   strings exactly matching the CSV so the parser stayed clean (0/39 unparseable).
3. **Debugging the fine-tune.** *Directed:* explain why the first fine-tune regressed and dropped
   `reaction` to 0.00. *Produced:* a diagnosis (underfitting) and a four-part fix — more epochs,
   smaller batch, balanced class weights, macro-F1 model selection. *Changed/overrode:* I applied
   only the epochs + batch-size changes; the class-weight/macro-F1 code errored in the notebook so
   I dropped it — yet `reaction` still recovered 0.00 → 0.50 F1, which showed the AI over-attributed
   the problem to class weighting when *underfitting* was the main cause.
4. **Surfacing error patterns.** *Directed:* find themes in the misclassifications. *Produced:*
   five candidate patterns. *Changed:* verified each against the confusion matrix and **discarded
   two** ("short posts fail", "sarcasm fails") that the data didn't support (see the error
   analysis above).

The label design, the decision to keep `reaction` despite its weak metrics, and all final
interpretations are the author's.
