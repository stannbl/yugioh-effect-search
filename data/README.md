# The eval data

The files are in the
[GitHub repository](https://github.com/stannbl/yugioh-effect-search/tree/main/data).

What the write-up's numbers were computed from. A card is its id (the
passcode printed on the card); there is no card text. Card names appear as
values (in a filter's `names` field, a label such as *a card named X*, and in
the value vocabulary of the rules) and in two notes: the tranche rules name
Exosister Irene, and one query's `unmapped` note names Banisher of the Light.
Pins: card scripts commit `2a569dcd`, card database of 2026-08-03. Each file
repeats them. The gaps and the gate come from frames compiled by this
project's compiler at commit `37bf094` (2026-11-19; not published). Tuned
Gemma and Gemini 3.8 Flash ran on 2026-11-18, on the frames before it;
Hydrogen and the untuned Gemma ran after it.

## retrieval/

| file | what it holds |
|---|---|
| `queries.json` | The 20 queries: the English (`asked_as`), the seed card's id, the printed filter every ranker ran after, the writer's conditions, scope, counting rules and expected size. `translation` is the query in the filter's language, as a Claude session wrote it; `unmapped` lists the parts it could not express. `fully_mapped` is true when nothing was dropped. |
| `verdicts.json` | Per query, card id → `yes`, `no` or `unsure`: the final verdict after both judges and a Claude session's rulings. Every F1 is against the `yes` cards. |
| `rankings_top100.json` | BM25's, ColBERT's and the reranker's top 100 per query, best first. |
| `rankings_full.json` | BM25's and ColBERT's full ranking per query: every card that passed the printed filter, best first. Needed for BM25's best cut-off (S05's is past rank 100) and the source card's ranks. |
| `filter_answers.json` | The filter's answer per query on compiled frames alone, by tier: `matched` (the answer) and `reached` and `undetermined` (the *can't tell* tiers, disjoint from `matched`). The filter's figures count `matched`: precision over the judged cards in it, F1 as below. |
| `llm_judge_answers.json` | Per query, card id → `true`/`false`: the local LLM judge's answer on each card of BM25's top 100. |
| `reranker_scores.json` | The reranker's score for each card of BM25's top 100, for the threshold baseline. |
| `timings.txt` | The filter's and the LLM judge's run times, as the scripts printed them, with the setup. |

## gapfill/

| file | what it holds |
|---|---|
| `gold.json` | The 439 held-out gaps. `unit` is `card id:effect index:field`. `label` is the gold value, or `not_stated` when the printed card does not state it. `decided_by` says how the label was reached (see below); `decided_by_v2`, where present, replaces it. `clear` marks 243 gaps. `reader_changed`, on the 182 labels the Opus reader decided, says whether it changed the label (true on 19; see below). |
| `predictions/*.json` | Each run's answer per unit: `kind` is `fill` (a value), `silent` (no answer) or `deny` (an empty answer: the card does not state it, the gold's `not_stated`), with `value`. Five seeds of the fine-tuned and of the untuned Gemma 4 E2B, two runs each of Gemini 3.8 Flash and Gemini 4 Hydrogen. |
| `rules/` | The labelling rules, the value vocabulary and the system prompt (see below). The eight worked examples are not included because they quote card text. |

**The rules and the prompts.** `rules/` holds the labelling rules the labels
were written under. The 439's first passes read an earlier version of
`declined-train-INSTRUCTIONS.md`, without the rules added after adjudication,
and with an action slot pooled over all the effect's actions (5 of the 439 are
action slots on effects the compiler reads with several actions). Gemini 3.8
Flash, Gemini 4 Hydrogen and the untuned Gemma received `system_prompt.txt`
with every rules file appended (all but `relabel-CONVENTION-20261127.md`,
which came after every run) and 8 worked examples. The fine-tuned Gemma
received only its part before "The answers you are compared with", and was
trained on labels written under those rules instead.

A gap names an effect by its index in the compiled frames, which are not
published here (they derive from the AGPL-licensed scripts). The gold and the
answers can be compared with each other without them.

**How a label was reached** (`decided_by`, and `decided_by_v2` where
present). Every reader below is a Claude model. I chose the labelling
conventions and which of the reviews' findings to fix, hand-checked 180 gaps
(in six seeded draws of 30, 11 of them among the 439) and set one field of
the 2026-11-27 relabel (below).
- `agreement`: two blind Claude passes gave the same label.
- `third`: they disagreed, and a third Claude pass settled it.
- `+adjudicated`: a blind Opus reader re-read the gap because one of four
  earlier model runs had answered differently from the label (one of them
  was Gemini 3.8 Flash, on an earlier version of the task). It saw the card,
  the script and the candidate values, with no model and no gold named, and
  kept the label or changed it. 182 of the labels went through its reading.
  On those, `reader_changed` is true where its ruling differed from the
  label it was given (19) and false where it kept it (163, of which 139 two
  passes had agreed on). Five of the 182 were rewritten after it: four by a
  rule that drops `TYPE_MONSTER` beside a monster subtype (a list means
  "or", so `["TYPE_MONSTER", "TYPE_XYZ"]` read as any monster; the rule
  narrows it to the subtype the card prints), and one by the `+spot`
  convention.
- `+spot`: changed by a convention I set in a spot check (a detached Xyz
  Material activates from `xyz_material`, not from the pile it lands in): 2
  of the 439, both on one card; one of the two was not itself in the check.
- `inplace:agreement`: relabelled under a later convention (an effect that
  changes a card where it is takes that zone as its source), by two blind
  passes that agreed.
- `decided_by_v2` (`step7:agreement`, `step7:third`): relabelled under three
  later conventions (alternatives in a filter, "all" with no number, and
  "this card"), by two blind passes and a third on their disagreements. It
  replaces `decided_by`.
- `decided_by_v2` `relabel:agreement`: relabelled on 2026-11-26 by two blind
  passes that agreed, under the conventions in force, after a review found
  the old label wrong (it required both targets to be of one archetype): 1
  of the 439. It replaces `decided_by`. The card-type rule (see "Fixes"
  below) then wrote its Field Spell as `TYPE_FIELD` alone.
- `decided_by_v2` `relabel:agreement+controller`: relabelled on 2026-11-27
  by two blind passes that agreed, under an added convention (a subtype two
  kinds share is written with the other kind excluded): 1 of the 439. It
  replaces `decided_by`. Both passes left out the controller; I kept it from
  the old label, as the card prints it ("from your Deck"). The convention is
  `rules/relabel-CONVENTION-20261127.md`; it came after every run, so no
  model saw it.

**`clear`** marks the 243 gaps whose final label came from two blind passes
that agreed, with no third pass and no adjudication: the text after the last
colon of `decided_by_v2` (or, without it, of `decided_by`) is `agreement` or
`agreement+spot` (one gap, whose agreed label my spot-check convention then
changed); `agreement+controller` is not, since one field came from the old
label, which the Opus reader had kept. 53 of them are relabels (`step7`,
`inplace`, `relabel`). Since adjudication was triggered by an earlier model's
disagreement, `clear` leaves out the gaps an earlier model disputed, except 27
whose disputed label a relabel later replaced. So scores on `clear` against
the rest measure that selection as well as difficulty.

**Fixes (2026-11-26 and 2026-11-27).** A list in one field means "or", so a
card kind beside one of its own subtypes reads as the whole kind. The
card-type rule drops the kind there: `TYPE_MONSTER` beside a monster subtype
and, since 2026-11-26, `TYPE_SPELL` beside `TYPE_FIELD` or `TYPE_QUICKPLAY`
and `TYPE_TRAP` beside `TYPE_COUNTER`, the Spell and Trap subtypes the rules
give to one kind only, which the compiler writes alone. The monster half is
wider: it drops `TYPE_MONSTER` beside subtypes another kind can carry (Ritual,
Pendulum, Token, Union and three others), since the compiler writes those
alone too, so "a Ritual Monster" becomes `TYPE_RITUAL` alone, any Ritual card.
In the 439 that touches two labels, `44221928:0:action.target_filter` and
`69811710:2:action.target_filter`, and on both cards the narrowed type is
exact: each also states an Attribute, which no Spell has. The rule had skipped
labels stored as `alternatives`. Fixed, it changed
`60394026:0:action.target_filter`: "a Ryzeal or an Xyz monster" had read as a
Ryzeal or any monster. `64187086:0:action.target_filter` was relabelled
(`relabel:agreement` above), and the extended rule then wrote its Field Spell
alone. `9553721:3:action.target_filter`, "a Spirit monster or a Ritual Spell",
had read as any Spirit monster, any Spell or any Ritual card. It was
relabelled (`relabel:agreement+controller` above), the Ritual Spell written as
`TYPE_RITUAL` excluding `TYPE_MONSTER`. No answer matched the old label and
none writes an exclusion, so no fill moved. The added convention was applied
to this relabel only; the card-type rule's labels keep their form, which on
the two cards named above (`44221928`, `69811710`) already names the cards an
exclusion would.

## How the numbers are computed

**Gap filling.** Pool every run of a model (five seeds, or two runs) and
compare each answer with its unit's gold `label`:
- A value and a label are equal when their canonical forms are: a single
  string is a one-item list, a list compares as a sorted list of strings (so
  order does not matter), and a filter object compares field by field, each
  field's values sorted, empty fields ignored. So `"1..1"` equals `["1..1"]`.
- **Precision** = right fills / fills. `deny` and `silent` answers are not
  fills and do not count.
- **Coverage** ("found the right value") = right fills / units whose label is
  stated (not `not_stated`).
- Intervals are a paired bootstrap over the cards that have units in the
  set (all 154 for the headline figures): 5,000 resamples with Python's
  `random.Random(20261101).choices` over the card ids in ascending order (as
  integers), the 2.5th and 97.5th percentiles.
- **The shared wrong answers** (25): gaps where Gemma seed 20261111 and
  Gemini run 1 both fill the same wrong value. Across the ten seed-and-run
  pairs the count runs from 21 to 29.

**Retrieval.** For each query, the right cards are the `yes` verdicts.
- **F1** = 2 × right returned / (returned + right). For a ranker at cut-off
  k, returned is its top k. The filter's F1 uses only the judged cards in
  `matched`: on 5 queries some returned cards were never judged (S20: 41 of
  1,021). Counting every returned card instead moves the mean from 0.454 to
  0.448.
- **Best cut-off** is each query's best k, chosen with the answers known.
  The **fixed cut-off** and the **threshold** are chosen on 10 queries and
  scored on the other 10, over 1,000 random half-splits (seed 20261122), each
  half used once to choose and once to score.
- **The filter minus another method** is a bootstrap over queries (5,000
  resamples, seed 20261101).

## Not reproducible from these files

- The gate figure (326 of 383 over the 591 gaps as served, which include the
  439, on 178 held-out cards) and its per-field rows: only the 439 scored gaps
  are published.
- The first comparison (F1 0.85 against 0.78, and 51/168 against 274/374):
  a different model, task and gold, not published.
- The commonest-label baseline (0.454, 0.526): it needs the training labels.
- The thinking-mode run (0.452 against 0.455, about 1,850 tokens a card) and
  the leakage check (12 test cards with a near-twin in training): neither run
  is published, and the check needs the training cards.
- How many of the 25 shared wrong answers follow a convention (about 17): a
  Claude session's reading of each one.
- Compiler coverage, and the 4 of 3,274 effects with a phantom hand-adding
  action: both need the frames.
- The run times (`retrieval/timings.txt`): they depend on the machine and on
  how many calls run at once.

