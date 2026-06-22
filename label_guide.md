# TakeMeter Label Guide — r/leagueoflegends

This is the annotation contract. Every comment in `data/dataset.csv` gets exactly
one of three labels. The boundary rules below — not gut feeling — decide the call.
When a comment makes you hesitate, log it in [edge_cases.md](edge_cases.md) with the
rule you applied.

## The three classes

| label | one-line definition |
|-------|---------------------|
| `analysis` | A structured argument backed by **specific, verifiable** evidence. |
| `hot_take` | A bold, confident opinion stated **without** supporting evidence. |
| `reaction` | An immediate **emotional** response to a specific event; little/no argument. |

### `analysis`
The post makes a claim *and supports it* with something checkable: a statistic, a
patch number, a named pro game or play, an item/ability interaction, a historical
comparison. The evidence is specific enough that someone could go verify it.

> "Yone's W shield scales 0.45 AP and patch 14.x added 20 base shield, so he
> out-trades most bruisers in the pre-6 window."

### `hot_take`
A confident judgment with **no** supporting evidence. The claim may even be correct
— that's irrelevant. What makes it a hot take is that it *asserts* instead of
*arguing*.

> "Yone is the most broken champion in the game right now and it's not close."

### `reaction`
An emotional response to a specific moment or event. The post is expressing a
feeling, not making a durable claim or an argument.

> "GENG WORLDS RUN LET'S GOOOO I'm actually shaking right now."

---

## Boundary rules (apply in this order)

1. **Evidence test — `analysis` vs `hot_take`.**
   The discriminator is *specific verifiable evidence*, **not** tone, length, or
   correctness. A comment clears the bar only if it cites **≥1 checkable fact**
   (stat, patch #, named game/play, item, mechanic) that is **load-bearing**.
   - *Checkable:* someone could go verify it.
   - *Load-bearing (deletion test):* remove the fact — if the argument collapses, it
     was support → `analysis`. If the claim stands unchanged, the "fact" was decorative
     hyperbole ("he's literally 100% winrate broken") → `hot_take`.
   Vague gestures ("he just wins lane", "everyone knows he's strong") never clear the
   bar → `hot_take`.

2. **Claim vs feeling — `hot_take` vs `reaction`.**
   - A durable evaluative **judgment** ("Faker is washed", "this champ is broken")
     → `hot_take`.
   - **Emotion about an event** ("I can't believe Faker just hit that", "this game
     is unwatchable") → `reaction`.
   If it would still make sense said calmly a week later, it leans `hot_take`; if it
   only makes sense in the heat of the moment, it leans `reaction`.

3. **Mixed comments — pick the primary intent.**
   Many comments react *and* argue. Label by the **dominant communicative intent**
   (the main clause / what the comment is really *for*). A burst of emotion with a
   tacked-on reason is still `reaction`; a real argument with an excited opener is
   `analysis` or `hot_take`.

4. **Out-of-scope → DROP (do not force-fit).**
   Remove the row from the dataset rather than mislabel it. Drop:
   - jokes / memes / copypasta
   - questions and build-help requests ("what runes for Ahri?")
   - meta / moderation / subreddit talk
   - pure agreement or one-word filler ("this", "facts", "+1")
   Record the discard policy here so the final class distribution is defensible.

---

## Quick decision tree

```
Is it expressing emotion about a moment, with no real argument? ── yes ─→ reaction
                         │ no
Does it cite a specific checkable fact to support its claim? ──── yes ─→ analysis
                         │ no
Is it a confident judgment/opinion? ──────────────────────────── yes ─→ hot_take
                         │ no
                      DROP (out of scope)
```

## Self-consistency check
After labeling, re-label a ~30-row random subset a day later without looking at your
first pass. Compare. Every disagreement goes in [edge_cases.md](edge_cases.md) and,
if it reveals a fuzzy rule, the rule above gets sharpened.
