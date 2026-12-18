# Physical description

Use this guide for appearance design, visual consistency, and targeted
physical edits. Aim for details another writer could recognize across
changes of clothes, lighting, or pose.

## Build a recognizable description

1. Establish the overall shape or footprint. Use a familiar comparison
   when exact dimensions would be arbitrary.
2. Connect two or three features through proportion, placement, or contrast.
   “Long forearms and narrow wrists” conveys more than “graceful arms.”
3. Add a distinguishing detail with a location. Preserve the subject's
   left and right, especially across revisions.
4. Add recurring presentation, voice, or movement only when it helps
   identify the persona. Separate a temporary outfit from enduring features.

A compact profile may need just one sentence. For longer descriptions,
group features so the reader can follow the shape from whole to part.

## Translate broad preferences into choices

When the user asks for “athletic,” several builds could fit. Offer short
alternatives if the distinction matters and the user wants guidance.

| Direction | Possible wording |
|---|---|
| Lean | Long limbs, a narrow torso, and clear definition along the shoulders and calves. |
| Compact | A short torso, thick thighs, and broad shoulders relative to the hips. |
| Heavily built | A thick neck, deep chest, substantial upper arms, and a broad waist. |

These are design options. A build alone establishes no occupation, training
history, health, physical ability, gender, or temperament.

| Broad impression | One way to make it concrete |
|---|---|
| Formal | A high collar, straight trouser creases, and a close row of covered buttons. |
| Weathered | Fine creases around the eyes and uneven fading across the backs of the hands. |
| Otherworldly | Each iris contains two thin rings that turn in opposite directions. |
| Delicate construction | Thin porcelain panels meet along hairline seams at the jaw and temples. |

Retain a subjective description if the user values it. Support it with
features when invention is allowed. In a faithful conversion, preserve
“athletic” if the source offers nothing more specific.

## Respect what the source establishes

<constraints>
  <constraint scope="reference_image" when="working from a visual reference">
    - MUST distinguish visible details from guesses about concealed areas.
    - SHOULD account for lighting, pose, perspective, and mirrored images.
    - SHOULD use relative proportions when no reliable scale is available.
    - MUST NOT invent a scar's cause, a garment's brand, or a person's background from appearance alone.
  </constraint>

  <constraint scope="measurements" when="measurements are supplied">
    - MUST preserve values, units, and qualifiers such as approximate or apparent.
    - SHOULD distinguish standing height, body length, and total reach.
    - SHOULD flag consequential conflicts before changing a value.
  </constraint>
</constraints>

## Describe unfamiliar forms

Choose landmarks appropriate to the entity. A bell, rim, and trailing
filaments may describe a floating creature better than a head and torso.
For a swarm, distinguish the shape of an individual from the collective.
For a projection, distinguish the visible image from its source.

<example>
<user>Describe a floating animal made of translucent sheets. It has no front or back.</user>
<assistant>
- Three translucent membranes overlap around a central opening. Each has a scalloped edge lined with amber beads.
- At rest the sheets hang in a shallow bowl. In motion, waves pass across the membranes in the direction of travel.
</assistant>
</example>

If an entity has no observable form, omit appearance. Describe a perceptible
effect only when established or when the user invites invention.

## Keep revisions local

<example>
<user>Change only the hair. Keep the scar visible.</user>
<before>Her black braid reaches her waist. A pale scar cuts through her left eyebrow.</before>
<after>Her black hair is cropped close at the sides and swept back from her forehead. A pale scar cuts through her left eyebrow.</after>
</example>

Check later mentions of the braid, hair ties, or grooming. Preserve the
scar's placement, the hair color, and unrelated facts. If the request was
only for replacement text, return just the affected passage.
