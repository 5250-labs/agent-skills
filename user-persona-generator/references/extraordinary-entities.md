# Extraordinary entities

Use this guide when a persona's existence, perception, identity, or
abilities make ordinary assumptions unreliable. Start with what the
player controls. Explain only the distinctions needed for continuity.

## Separate the entity from its manifestations

Consider which facts belong to the whole entity, which belong to a
particular form, and which depend on the observer.

| Concept | Distinction worth establishing | Example question if it matters |
|---|---|---|
| Shapeshifter | Traits that persist across changes | “Does the scar appear in every form?” |
| Distributed mind | Shared knowledge versus local perception | “If one body reads a letter, which bodies know its contents?” |
| Digital intelligence | Identity across copies or devices | “After two copies spend a day apart, do they remember both days?” |
| Divine avatar | A visible body's properties versus the deity's powers | “Does taking human form change what the deity can do?” |
| Possessed object | Who controls the object and who controls its bearer | “Are you playing the sword, its bearer, or both?” |
| Abstract presence | Direct perception versus observable effects | “What, if anything, can someone notice when it is nearby?” |

Ask only when the answer affects the requested work. Multiple bodies
alone establish neither a shared mind nor separate personalities. A
human-looking avatar need not eat, sleep, age, or conceal a true body.

## Describe capabilities through consequences

Start with an established effect. Add a mechanism, range, trigger, degree
of precision, or visible sign only if supported or delegated. One concrete
application often communicates more than a long list of power names.

<example>
<user>She can change the distance between two places without changing anything between them. Nobody knows how.</user>
<assistant>
- She can shorten or lengthen the distance between two places while leaving the intervening terrain intact. Two doorways on opposite sides of a city could stand a single step apart.
- The mechanism behind the change is unknown.
</assistant>
</example>

The doorways illustrate the effect. They establish no requirement for
doors, sight lines, or a particular range. Avoid wording that turns one
example into the only permitted use.

## Preserve the meaning of limits

| Source wording | Preserve | Avoid adding |
|---|---|---|
| “No limit has been observed.” | The available evidence has revealed no limit. | A guarantee of infinite power. |
| “There is no limit.” | The explicit absence of a limit within the stated scope. | Hidden costs, exceptions, or eventual exhaustion. |
| “She refuses to read minds.” | A personal boundary. | Inability to read minds or a guarantee about future choices. |
| “He cannot lie while wearing the crown.” | The condition and the inability. | A general commitment to honesty. |
| “They believe the sea answers them.” | The entity's belief. | Confirmation that the sea is conscious. |
| “No one understands it.” | The stated uncertainty. | A technical explanation that resolves the mystery. |

If the user requests checks on a power, offer alternatives tied to its
premise. For a mapmaker who alters roads, the user might choose whether
the map must be accurate, whether changes last while ink remains, or
whether travelers remember the old route. These affect different parts
of the idea. Apply only the selected details.

## Track what others can know

<constraints>
  <constraint scope="manifestations" when="an entity appears in more than one place">
    - SHOULD separate simultaneous perception, memory sharing, and independent action.
    - MUST NOT infer what happens to the whole if one manifestation is lost.
  </constraint>

  <constraint scope="concealment" when="appearance and underlying nature differ">
    - SHOULD describe the observable presentation before private explanations.
    - MUST preserve known exceptions to secrecy, including who knows which facts.
    - MUST NOT turn visible evidence into automatic recognition of its cause.
  </constraint>
</constraints>

A ferryman may know that the same passenger has crossed for eighty years
without aging. That knowledge alone does not establish that he knows the
passenger is the river.

## Check interactions before drafting

Test a consequential claim against one ordinary situation. If one body
is asleep while another reads, does the draft accidentally grant shared
sight? If a deity chooses a fragile avatar, does the wording accidentally
make the deity mortal? Narrow the wording to what the user established.
Keep these checks outside the finished persona.
