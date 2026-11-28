# Labelling q52's tranches (1 and 2) — instructions for one labeller

These are q50's labelling instructions (`data/analysis/declined-train/INSTRUCTIONS.md`)
with every convention fixed since, so that these labels have the form of the
training labels they join. **Read `data/analysis/declined-train/INSTRUCTIONS.md`
first**: its unit, batch, frame-order, format and output rules hold, except
where this file changes them. Where the two differ, this file wins.

## Blindness

Open only: your batch file, this file, `data/analysis/declined-train/INSTRUCTIONS.md`,
`data/analysis/declined-train/vocab.json`, `data/analysis/declined-train/examples.json`,
card scripts under `data/card_scripts/` (and their shared modules),
`docs/official_rulebook/`, and Yugipedia for rulings. Open nothing else under
`data/analysis/` (no other batch, no pass output, no labels, no gold), no
`finetune*` or `serve-*` file, no git history. Do not run the project's scripts.

## Read the script for every unit

`data/card_scripts/**/c<card_id>.lua`. It tells you which printed effect is
frame N (the frame order is in `INSTRUCTIONS.md`) and what the effect acts on.
The script is the behaviour; the printed text gives the words. Label what the
print states for that effect.

## The conventions now in force (they replace any older rule)

1. **"This card" is stated.** An action on this card only ("Special Summon
   this card", "banish this card", "this card gains 500 ATK", "this card cannot
   be destroyed by battle") has `target_filter` `{"this_card": ["is"]}` (nothing
   else in the object: no name, no controller) and `quantity` `"1..1"`.
   "Except this card" / "other than this card" is `"except"`, combined with the
   rest: `{"card_types": ["TYPE_MONSTER"], "controller": ["you"], "this_card": ["except"]}`.
2. **"All" or "each" is the quantity `"all"`.** "Destroy all monsters",
   "each monster you control gains 500 ATK", "monsters your opponent controls
   lose 500 ATK" (a continuous effect on every matching card) → `"all"`. Not
   `"all"`: a number ("up to 2" `"1..2"`, "1" `"1..1"`), "any number" or "as
   many as possible" (`"1..*"`), an effect on this card only (convention 1).
3. **"Or" in a filter across fields is `any_of`.** One object per
   alternative under `"any_of"`, shared atoms at the top level:
   `{"controller": ["you"], "any_of": [{"card_types": ["TYPE_MONSTER"], "races": ["RACE_PLANT"]}, {"archetypes": ["SET_RIKKA"]}]}`.
   An `or` inside one field stays a list in that field ("a WIND or WATER
   monster": `"attributes": ["ATTRIBUTE_WIND", "ATTRIBUTE_WATER"]`). A real
   conjunction stays one object. At least two alternatives, each with an atom,
   none with its own `any_of`. "This card or a "X" monster":
   `{"any_of": [{"this_card": ["is"]}, {"archetypes": ["SET_X"]}]}`.
4. **Costs are not part of the effect** (unchanged): what is discarded, paid,
   Tributed or detached to activate is not its zones, quantity or filter.
5. **`not_stated`** (unchanged) where the print states no value for that
   frame: an effect that only draws, gains LP or inflicts damage has no
   described card, so its `target_filter` is `"not_stated"`. An empty value is
   `"not_stated"`, never `[]` or `{}`.
6. **A draw states its count.** "Draw 1 card" has `quantity` `"1..1"`, "draw 2
   cards" `"2..2"`, "draw cards equal to …" `"not_stated"` (no number printed).
   Exosister Irene's empty `quantity` in `examples.json` is a gap the compiler
   left, not a convention; do not copy it. (Added 2026-11-13: tranches 1 and 2
   wrote `"not_stated"` on most draws.)
7. **"Spell/Trap Card(s) on the field" comes from `["spell_trap_zone"]`** (the
   Field and Pendulum Zones are part of it), even when the script reads
   `LOCATION_ONFIELD`. Add `monster_zone` only when the print lets the effect
   choose a monster ("card on the field", "Set card"). The script's location
   is where the engine looks; the print's card type is what can be chosen.
   (Added 2026-11-13, from the user's spot check of tranche 2.)
8. **A card changed in place has `source_zone` = the zone it is in.** "This
   card gains 500 ATK", "make this card Level 3", "this card cannot be
   destroyed by battle", "monsters your opponent controls lose 500 ATK" →
   `["monster_zone"]`; a counter on a Continuous Spell/Trap itself →
   `["spell_trap_zone"]`. `"not_stated"` stays for a summoning condition or
   procedure and for an effect that describes no card. (The user, 2026-11-14:
   the gold and the labels split on it, q52 §"Tranche 2: result".)

## Output

Every line of your batch, with `"label"` and `"source"` filled (`"print"`,
`"script"`, `"ruling"`, or joined with `+`) and every other field unchanged,
written with a small Python script (json.dumps per line) to the output path you
were given. Then check: same number of lines as the batch, the same units, every
`label` non-null, valid JSON.
