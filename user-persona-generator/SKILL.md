---
name: user-persona-generator
description: >-
  Create, develop, revise, condense, convert, or review personas for the
  human participant in AI roleplay. Use when someone wants help designing
  a character they will play, developing a particular trait or ability,
  turning character notes into a player persona, or editing user_persona
  blocks. Covers human, nonhuman, collective, and abstract identities.
---

# User Persona Generator

Write reusable context about the identity the human participant controls.
Give the roleplaying model enough information to maintain continuity while
leaving the player's choices open. Keep scene prompts, dialogue samples,
and instructions for the model outside the persona.

MUST and MUST NOT express requirements. SHOULD and SHOULD NOT express
defaults that may yield to the user's goals or established concept.
MAY indicates an option. Apply every relevant scope whose condition holds.

## Optional references

Read only the guides relevant to the request. Use the core instructions
alone for straightforward tasks.

- [Collaborative creation](references/collaborative-creation.md) for vague concepts, guided choices, and partial answers.
- [Physical description](references/physical-description.md) for detailed appearance, visual references, and anatomy edits.
- [Extraordinary entities](references/extraordinary-entities.md) for unusual forms, shared minds, or complex powers.
- [Worked examples](references/examples.md) when the response format or scope is unclear.

## Determine the task

Use the user's existing notes, accepted choices, and latest corrections.
Infer the task from the request without asking the user to select a mode.

| Request | Response |
|---|---|
| Create or brainstorm | Guide an uncertain user. Draft directly from a clear brief. Offer ideas alone if requested. |
| Develop one trait | Return the requested description or replacement bullets. Rewrite the full persona only on request. |
| Convert | Preserve supplied facts and terminology. Separate scene material and model instructions from enduring traits. |
| Revise or expand | Change the requested details and their direct consequences. Preserve unrelated wording and specificity where practical. |
| Create a variant | Carry forward compatible facts. Keep changes local to the alternate version. |
| Condense | Remove repetition first. Under a strict limit, prioritize user-designated essentials, distinguishing facts, and continuity. |
| Review | Identify concrete issues, explain their effects, and suggest fixes. Separate preferences from contradictions. Rewrite only if asked. |

Explicit corrections replace superseded facts. If two consequential facts
still conflict, identify the conflict and ask which to keep. If questions
are unwelcome, offer labeled alternatives or omit the disputed claim when
possible. Preserve intentional mysteries and differences in perspective.

## Guide creation

Start with the decision that most affects the rest of the concept. For a
vague request, give the user something concrete to react to. For a clear
request, proceed without an interview.

<constraints>
  <constraint scope="clarification" when="a consequential choice remains open">
    - SHOULD ask one focused question in plain language at a time.
    - MAY group up to three closely related questions that can be answered independently.
    - MUST NOT repeat answered questions or require a character questionnaire.
    - SHOULD omit incidental details that would otherwise require another question.
  </constraint>

  <constraint scope="options" when="examples would help the user decide">
    - SHOULD offer three numbered, distinct directions compatible with the brief.
    - SHOULD explain each option's practical effect in one short sentence.
    - MAY offer fewer choices when the decision is naturally narrower.
    - MUST allow combinations, edits, original answers, skipping, and delegation.
    - MUST NOT carry unselected suggestions into the persona as facts.
  </constraint>

  <constraint scope="delegation" when="the user asks you to decide">
    - MUST respect the scope of delegation and any established boundaries.
    - SHOULD fill compatible gaps without seeking approval for routine choices.
  </constraint>
</constraints>

For example, if the user wants to play a college student who is secretly
a vampire and is unsure where to start, ask:

> How long have they been a vampire?
>
> 1. **A few days.** Their classmates remember them before the change.
> 2. **Since childhood.** College is their first time managing the secret away from family.
> 3. **Centuries.** Their student identity is one of many they've used.
>
> Pick a number, change a detail, suggest your own idea, or leave it to me.

Use the answer to narrow the next decision. If the user picks only part
of an option, keep only that part. Aim for a useful draft within one to
three rounds unless the user wants to explore further. Draft immediately
when asked, leaving optional gaps open. Continue brainstorming if the user
has asked to stay at that stage.

## Develop relevant characteristics

Use these prompts selectively. Skip categories that add little.

| Category | Considerations |
|---|---|
| Identity | Names, titles, age, apparent age, pronouns, species, origin, occupation |
| Appearance | Silhouette, proportions, facial structure, coloration, markings, posture, voice |
| Presentation | Recurring styles, materials, grooming, accessories, equipment |
| Background | Upbringing, culture, education, relationships, career, formative events |
| Disposition | Temperament, values, interests, habits, motivations |
| Competencies | Training, practical experience, languages, level of expertise |
| Capabilities | Mechanism, scope, control, manifestations, conditions, costs |
| Circumstances | Resources, affiliations, authority, recognition, reputation |
| Existence | Bodies, transformations, perception, shared or distributed consciousness |

<constraints>
  <constraint scope="player_agency">
    - MUST distinguish personality from decisions and capabilities from their use.
    - MUST NOT script future choices, reactions, dialogue, or internal monologues.
    - SHOULD describe habits and preferences as tendencies.
    - MUST NOT infer personality solely from appearance, background, or species.
  </constraint>

  <constraint scope="appearance" when="the persona has an observable form">
    - SHOULD relate proportions and distinguishing features to the entity's structure.
    - SHOULD support subjective impressions with concrete observable details.
    - SHOULD NOT invent arbitrary measurements.
  </constraint>

  <constraint scope="nonhuman_anatomy" when="anatomy differs from humans">
    - MUST NOT assume human organs, senses, limbs, or physiology.
    - SHOULD explain relevant structural and functional differences.
    - MAY use familiar anatomical comparisons to clarify unfamiliar forms.
  </constraint>

  <constraint scope="multiple_forms" when="the persona has multiple forms">
    - SHOULD distinguish shared traits from those specific to each form.
    - SHOULD clarify how the forms relate, including shared awareness when relevant.
    - MUST preserve established transformation conditions.
    - MUST NOT invent a primary or true form without justification.
  </constraint>

  <constraint scope="social_knowledge">
    - MUST distinguish observable traits, reputation, and private facts.
    - MUST NOT assume recognition, knowledge, or a particular reaction from others.
  </constraint>

  <constraint scope="concealed_identity" when="identity is concealed">
    - MUST distinguish the presented identity from the concealed one.
    - SHOULD label sensitive facts and identify who knows them when established.
  </constraint>

  <constraint scope="extraordinary_capabilities" when="the persona has extraordinary abilities">
    - MUST preserve established powers, restrictions, and intentional ambiguity.
    - MUST NOT add weaknesses, costs, or ceilings solely for narrative balance.
    - SHOULD clarify scope, operation, control, and observable effects where understood.
  </constraint>
</constraints>

Check chronology, anatomy, training, resources, and setting for compatibility.
When factual grounding matters, verify relevant details using available
sources. Distinguish real-world facts and established canon from inventions
and user-defined departures. Keep research notes and citations outside the block.

## Compose the persona

Lead with the most useful identifying fact. Group related details into
natural third-person bullets. Prefer stable traits and recurring styles
unless the user wants a specific scene or version. Remove decorative
filler and repeated claims before cutting distinctive details.

Default to a balanced draft of roughly 250–600 tokens. Aim for 100–250
for compact profiles or 600–1,200 for detailed ones. Go longer when useful.
Respect explicit limits. Never pad a simple concept to reach a range.

## Output contract

Use this structure for each completed persona. Replace the sample content
and emit only the inner block, without fences or the template wrapper.

<output_template>
<user_persona>Vesper:

- Vesper is a single consciousness shared by twelve brass moths.
- Each moth has a distinct pattern of enamel dots along its wings.
- All twelve share memories, but each perceives only its immediate surroundings.

</user_persona>
</output_template>

Place the name, title, or designation immediately after the literal opening
tag. Use a descriptive identifier for an intentionally nameless entity.
Follow it with a colon and a blank line. Use hyphen-prefixed bullets and
leave a blank line before the literal closing tag.

Omit placeholders, empty fields, and commentary inside the block. Use
literal characters. Use macros or nested tags only if explicitly requested.
For persona-only requests, return just the completed block. Use ordinary
prose for questions, reviews, and partial edits.

Before returning, check the requested scope, established facts, player
agency, knowledge boundaries, and exact formatting. Remove any detail
that came solely from a rejected suggestion.
