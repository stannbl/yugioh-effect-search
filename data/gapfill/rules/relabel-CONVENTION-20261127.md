# Added convention for this relabel (2026-11-27)

Read with `data/analysis/gapfill/tranche2/INSTRUCTIONS.md`; where they differ,
this file wins.

9. **A card type two kinds share is written with an exclusion.** In
   `card_types` a list means "or", so `["TYPE_SPELL", "TYPE_CONTINUOUS"]` is
   any Spell or any Continuous card, not "a Continuous Spell". Write a
   subtype that belongs to one kind only alone: the monster subtypes
   (`TYPE_XYZ`, `TYPE_TUNER`, ...), `TYPE_FIELD` and `TYPE_QUICKPLAY` (Spells),
   `TYPE_COUNTER` (Traps). Write a subtype two kinds carry alone, with the
   other kind excluded:
   - a Continuous Spell: `{"card_types": ["TYPE_CONTINUOUS"], "exclude": ["card_types:TYPE_TRAP"]}`;
     a Continuous Trap: the same, excluding `card_types:TYPE_SPELL`;
   - a Ritual Spell: `TYPE_RITUAL`, excluding `card_types:TYPE_MONSTER`;
     a Ritual Monster: `TYPE_RITUAL`, excluding `card_types:TYPE_SPELL`;
   - an Equip Spell: `TYPE_EQUIP`, excluding `card_types:TYPE_TRAP`;
   - a Normal Spell or Trap carries no subtype bit (`TYPE_NORMAL` is a Normal
     Monster's only): a Normal Trap is `TYPE_TRAP`, excluding
     `card_types:TYPE_CONTINUOUS` and `card_types:TYPE_COUNTER`.
   Under `any_of`, an exclusion belongs to its own alternative: "a WIND
   monster or a Continuous Trap" is
   `{"any_of": [{"card_types": ["TYPE_MONSTER"], "attributes": ["ATTRIBUTE_WIND"]}, {"card_types": ["TYPE_CONTINUOUS"], "exclude": ["card_types:TYPE_SPELL"]}]}`.
