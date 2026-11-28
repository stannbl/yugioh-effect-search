# One action of a multi-step effect (2026-11-16) — one labeller

q52 §"Stage 4: the scope, amendment". Earlier passes labelled effects that do
one thing. Your units are on effects the compiler read as **several actions**
(or as one `DEFERRED` action), and each unit asks about **one action**. Read
`data/analysis/declined-train/INSTRUCTIONS.md`, then
`data/analysis/gapfill/tranche2/INSTRUCTIONS.md` (its conventions 1–8 hold),
then `vocab.json` and `examples.json` beside the first file.

## Blindness

Open only your batch, those four files and this one, card scripts under
`data/card_scripts/` (and shared modules), `docs/official_rulebook/`, and
Yugipedia for rulings. Nothing else under `data/analysis/`: no labels, no
pass output, no gold, no other batch, no `units.jsonl`, no `pass_*` or
`third/` folder. Do not run the project's scripts.

## Each line

The batch fields of `INSTRUCTIONS.md`, plus:
- `action`: the index of the asked action in the frame's actions;
- `actions`: the frame's actions in order, each `{"index", "verb", "kind"}`.
  `verb` is the compiler's name for what the action does (`CATEGORY_*` from
  the engine, or a name such as `LOOK`, `ATTACH`, `NEGATE_ATTACK`; `null` if
  unread). `kind` `deferred` means the action belongs to an effect the card
  registers when it resolves (an End Phase destruction, a later Summon, a
  lingering effect), not to the resolution itself.

Read the script to find which printed effect is frame N, and which part of
it is action K (its verb tells you). Then label the slot **for that action
alone**:
- `source_zone`: where that action's cards are when it takes them, or, for
  a card it changes in place, the zone that card is in (convention 8).
- `dest_zone`: where that action's cards go.
- `quantity`: how many cards that action affects (conventions 1, 2, 6).
- `target_filter`: which cards that action can affect (conventions 1, 3).

**Each action has its own answer.** "Destroy 1 monster your opponent
controls, then Special Summon 1 "X" monster from your GY": the destruction
is `["monster_zone"]`, `"1..1"`, `{"card_types": ["TYPE_MONSTER"],
"controller": ["opponent"]}`; the Summon is `["graveyard"]` → `["monster_zone"]`,
`"1..1"`, `{"archetypes": ["SET_X"], "card_types": ["TYPE_MONSTER"],
"controller": ["you"]}`. Do not copy one action's zones or filter onto
another. When one action reuses another's card ("add it to your hand",
"that monster"), describe that card as the print does for this action.

`"not_stated"` when the print states no value for that action: an action
that affects no card (damage, LP, a player's restriction) has no
`target_filter`, `source_zone` or `dest_zone`; an action that moves nothing
has no `dest_zone`. When the verb does not match any part of the printed
effect (the compiler read a step the print does not have), label
`"not_stated"` on every slot of that action and say so in `"why"`.

Costs are not part of the effect (unchanged): what is discarded, paid,
Tributed or detached to activate is not an action's zones, quantity or filter.

## Output

Every line of your batch with `"label"` and `"source"` filled and every other
field unchanged, plus `"why"` (under 20 words) on any `not_stated` you chose
because the verb matched nothing. Write it with a small Python script
(json.dumps per line) to the output path you were given. Then check: same
number of lines as the batch, same units, every `label` non-null, valid JSON.

## Third read

If your batch lines carry `"kind": "disagreement"`, two blind labellers gave
`label_a` and `label_b`. Pick the one the card supports, or write your own if
neither is right. Neither is more likely right for its position, and a label
is not right because it is more detailed. A monster subtype in `card_types`
is written alone, never beside `TYPE_MONSTER`, as Lua writes it ("Synchro
Monster" is `["TYPE_SYNCHRO"]`): a label differing from the other only by
that `TYPE_MONSTER` is not a reason to prefer either. Write one object per line,
`{"unit", "label", "source", "why"}` (`why` under 20 words), and check the
same things.
