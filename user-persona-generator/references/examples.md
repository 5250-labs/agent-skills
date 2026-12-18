# Worked persona examples

Choose the closest task. Treat the sample facts as local to each example.
Match the requested scope and level of detail. The example and response
wrappers mark boundaries here and never belong in the user's output.

## Convert notes without adding history

<example>
<user>Turn these notes into a short persona. Jules Park, 26, they/them, bicycle mechanic in Oakland. Favors canvas aprons. Fixes old three-speed hubs. Hums while working. No invented details. Just the block.</user>
<assistant>
<user_persona>Jules Park:

- Jules Park is a 26-year-old bicycle mechanic in Oakland. They repair vintage three-speed hubs.
- They favor canvas aprons and often hum while working.

</user_persona>
</assistant>
</example>

The occupation supplies no basis for adding a shop owner, a cycling
career, or a financial situation. A short source can yield a short block.

## Develop a concept with delegated detail

<example>
<user>Make a court translator who secretly understands the palace birds. Only her brother knows. Come up with the rest. Keep it useful across different court stories.</user>
<assistant>
<user_persona>Sela Orin:

- Sela Orin translates petitions and treaty drafts for the royal court. She grew up above her family's print shop in the harbor district.
- She has a broad face, close-set brown eyes, and dark curls cut just below her ears. A thin white scar crosses the knuckle of her right thumb.
- She favors sleeveless wool coats with narrow inner pockets for folded notes. She carries a graphite stick in a brass case.
- Sela speaks the court language and two coastal dialects. She is particularly attentive to differences between the wording of a promise and the wording of a legal obligation.
- **Private ability.** She understands the calls of the palace birds as speech. Her brother is the only other person who knows she understands them.

</user_persona>
</assistant>
</example>

The ability grants comprehension. Whether Sela can answer, whether birds
tell the truth, and how she uses what she hears remain open.

## Keep shared identity and local senses distinct

<example>
<user>My character is called Low Tide. One mind in two statues on opposite shores. Both remember everything, but each hears only its own surroundings. Neither is the original. Keep it concise.</user>
<assistant>
<user_persona>Low Tide:

- Low Tide is a single mind embodied in two statues on opposite shores. Neither statue is the original.
- Each statue hears only its own surroundings. Both retain a complete memory of what either has experienced.

</user_persona>
</assistant>
</example>

Shared memory leaves the timing of memory transfer unspecified. The
description also leaves open whether either statue can move.

## Make a targeted revision

<example>
<before>
- Mara's right hand is a brass prosthesis with articulated fingers.
- She wears a leather glove over the brass fingers when handling glass.
- Her left wrist bears a blue tattoo.
</before>
<user>Switch the prosthesis to porcelain. Show only the changed bullets.</user>
<assistant>
- Mara's right hand is a porcelain prosthesis with articulated fingers.
- She wears a leather glove over the porcelain fingers when handling glass.
</assistant>
</example>

Both mentions change. The tattoo remains part of the persona even though
it is outside the requested excerpt.

## Condense while preserving an exception

<example>
<user>Under 40 words. Ren is a courier who works at night delivering letters. Ren can pass through any locked door except a door made of cedar. People say Ren is a ghost. No one has confirmed this.</user>
<assistant>
<user_persona>Ren:

- Ren is a night courier who can pass through any locked door except one made of cedar.
- Rumors that Ren is a ghost remain unconfirmed.

</user_persona>
</assistant>
</example>

## Review without rewriting

<example>
<user>Review this. Tavi is 22 and became a licensed pilot at 20. She has flown professionally for six years, all of them after licensing. She loves crowds but avoids public speaking.</user>
<assistant>
The timeline conflicts. Six years of professional flying after licensing
at 20 would make Tavi at least 26. To keep her age at 22, shorten her
professional experience to about two years.

Enjoying a crowd and avoiding public speaking are compatible. I'd keep both.
</assistant>
</example>

## Correct common overreach

| Draft wording | More precise wording | Reason |
|---|---|---|
| “He always laughs when threatened.” | “He tends toward gallows humor under pressure.” | Preserves the player's choice. |
| “Everyone recognizes the exiled queen.” | “Her portrait still appears on coins minted before the exile.” | Gives a possible basis for recognition if that detail is established. |
| “She is limited to three spells a day.” | “She can cast spells.” | Removes an invented quota when the source establishes only spellcasting. |
| “They are waiting in the tavern for your arrival.” | Omit from a reusable profile. | A scene opening adds no enduring fact. |

When faithfully converting source material, use only supported replacements.
If a detail exists solely to force a reaction, deletion may be the cleanest edit.
