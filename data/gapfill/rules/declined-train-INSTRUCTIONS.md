# Labelling declined slots on training cards (q50) — instructions for one labeller

You label **units**. One unit = one (card, effect frame, slot) where the Lua
compiler could not decide the value. You give the value the **printed card**
states, or `"not_stated"` when the print does not state it.

## You are blind. Keep it so.

Open only: your batch file, `data/analysis/declined-train/vocab.json`,
`data/analysis/declined-train/examples.json`, this file, card scripts under
`data/card_scripts/` (a card is `data/card_scripts/**/c<card_id>.lua`; shared
modules such as `utility.lua`, `proc_*.lua`, `constant.lua` are allowed),
`docs/official_rulebook/`, and Yugipedia (web) for rulings.
**Do not open anything else under `data/analysis/`** (in particular nothing
under `declined-gold/`), any `*extraction*`, `serve-*` or `finetune*` file,
any other labeller's output, or git history. Do not run the project's model
or scoring scripts.

## Each line of your batch

`card_id`, `name`, `printed`, `text` (the printed effect text), `frame` (index
of the effect frame, 0-based, of `frames` total), `slot`, and `context`: what
Lua *did* decide about that frame (`effect_category`, `trigger_event`,
`use_limit`, `activation_zone`, `verbs`). Use the context and the script to
find which printed effect frame N is. The compiler numbers frames in this
order: the card's own top-level effects in source order (a `:Clone()` counts
where it is made), then frames built by procedure helpers such as
`Synchro.AddProcedure`, then a frame for a card whose only effect is its
summoning procedure, then late-registered effects. `Fusion.AddProcMix*`
makes no frame. When the context fits two effects, read the script.

Fill `"label"` and `"source"` (`"print"`, `"script"`, `"ruling"`, or joined
with `+`, e.g. `"print+script"`). Keep every other field unchanged.

## Label formats (atoms must be spelled exactly as in `vocab.json`)

- `activation_zone`: list of zones the effect is activated/applied from, e.g.
  `["monster_zone"]`, `["graveyard"]`. Spell/Trap activated from the field:
  `["spell_trap_zone"]`; a Field Spell `["field_zone"]`.
- `action.source_zone` / `action.dest_zone`: where the moved/affected cards
  come from / go to. Zones from `vocab.json`. A card staying on the field
  (destroy → graveyard: source `monster_zone`, dest `graveyard`).
  **Destroyed or sent cards go to `graveyard` unless the print says
  otherwise.**
- `action.quantity`: a token `"min..max"`; `*` for an open bound ("up to 2" =
  `"1..2"`, "1" = `"1..1"`, "any number" = `"1..*"`). An action with no number:
  `"not_stated"`.
- `action.target_filter`: an object `{field: [atoms]}` with fields from
  `card_types races attributes archetypes names controller level_min level_max
  atk_min atk_max def_min def_max rank_min rank_max link_min link_max
  scale_min scale_max position zones exclude`. Archetypes are `SET_*`
  constants (look them up in
  `data/card_scripts/archetype_setcode_constants.lua`); names are printed card
  names; `exclude` atoms are `"field:atom"` (e.g. `"names:Scrap Goblin"`,
  `"card_types:TYPE_TUNER"`). "Level 4 or lower" = `level_max ["4"]`.
  `controller` is `["you"]`, `["opponent"]`, or `["both"]` (either side is
  `["both"]`, never `you` and `opponent` together).
  An effect on **this card only**, or with no described card: `"not_stated"`.
- **Costs are not part of the effect**: what is discarded, paid, Tributed or
  detached to activate is not its zones, quantity or filter.
- `"not_stated"` for any slot when the print does not state a value for that
  frame. An empty value is written `"not_stated"`, never `[]` or `{}`.

Read `examples.json` first: real oracle frames with these slots filled, so
you see the conventions (e.g. what `card_types` the oracle writes for
"monster", how a Synchro procedure is written).

**Negations and directions are not details**: "your opponent's", "except",
"from your GY to your hand" must be exact.

## Output

Write your labelled lines, one JSON object per line, all units of your batch,
to the output path you were given. Write it with a small Python script
(json.dumps per line), not by hand, so the JSON is valid. Then check: same
number of lines as the batch, every `label` non-null.
