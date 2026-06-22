# Edge Case Log

Every comment that made annotation hard goes here: the text, the call I made, and
the rule from [label_guide.md](label_guide.md) that decided it. This log is a
deliverable — it documents *why* the dataset looks the way it does, and it's where
fuzzy rules get sharpened.

| # | comment (trimmed) | tension | label chosen | rule applied / note |
|---|-------------------|---------|--------------|---------------------|
| 1 | _e.g._ "Yone is broken, he just wins every matchup lol" | analysis vs hot_take | `hot_take` | "wins every matchup" is a vague gesture, no checkable fact → fails the evidence test (rule 1) |
| 2 | _e.g._ "OMG that baron steal just won them the series, insane" | reaction vs hot_take | `reaction` | emotion about a specific moment, no durable judgment (rule 2) |
| 3 | (row1) "Dopa…doesn't think he's a good tf player…understanding…allows him to climb rank 1" | analysis vs hot_take | `analysis` | named player + "climbs rank 1" is checkable & supports the claim — but it's reasoning, not a hard stat. Kept as analysis. |
| 4 | (row3) "league is more fun to think about than to actually play…anyone else feel this way?" | hot_take vs drop | `hot_take` | introspective opinion w/ no support; not tied to a momentary event so not `reaction`. Could defensibly be dropped as a pure discussion prompt. |
| 5 | (row6) "titanic hydra on jhin because AA reset for 3rd to 4th auto is insane" | analysis vs hot_take | `analysis` | very short, but cites a real load-bearing mechanic (AA reset) as the reason. Deletion test passes → analysis. |
| 6 | (row9) "judging from leaked clips + dev blog he's gonna skulk in shadows and atomize you" | analysis vs hot_take | `hot_take` | sources are gestured, not specific/load-bearing; delete them and the claim still stands → decorative → hot_take. |
| 7 | (row10) "2000 LP not enough for Challenger on EUW [op.gg link]…crazy how the ladder exploded" | analysis vs reaction | `analysis` | leads with a checkable, sourced stat (load-bearing) even though it ends in discussion questions + mild "crazy". Primary substance is the fact. |

## Recurring patterns to watch
- **"Stat-flavored" hot takes:** a number that sounds like evidence but isn't used to
  support the claim (e.g. "he's 70% winrate broken" as hyperbole) → still `hot_take`.
- **Calm reactions:** low-affect disappointment with no argument ("well, that's over")
  is `reaction`, not `hot_take`.
- **Argument fragments:** a real reason given in shorthand to insiders may still be
  `analysis` if the cited fact is checkable.

## Discard tally
Track how many rows were dropped and why, so the class distribution is defensible.

| reason | count |
|--------|-------|
| joke / meme | ~15 |
| question / build-help | ~15 |
| one-word / pure agreement / low-content filler | ~43 |
| empty / "nan" cell | 6 |
| off-topic tool release + tool support chatter | 7 |
| off-topic social / cosplay thread | 6 |
| low-signal anecdote / conversational reply | ~8 |
| link / clip / news title (no take) | 5 |
| bot / automod message | 1 |
| duplicate of an existing row | 3 |

_Counts cover batch 1 (manual paste) + batch 2 (239-row scrape). ~104 of the 239 scraped
rows were dropped — the scrape pulled a lot of agreement/filler/off-topic, which is expected._
