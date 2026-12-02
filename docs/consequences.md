# Consequences

Every Miss card the Player selects brings a **Consequence**, introduced by the GM. The card's value sets how large the Consequence is, and its suit sets its [Domain](entities-and-capabilities.md#domains). Every Consequence is either a Condition or a Complication.

## Consequence Rating

The value of the Miss card sets the **Consequence Rating**, from 1 to 5. The higher the value, the larger the Consequence.

| Miss Card Value | Consequence Rating |
| --------------- | ------------------ |
| Ace, 2          | 1                  |
| 3 to 5          | 2                  |
| 6 to 9          | 3                  |
| 10, Jack        | 4                  |
| Queen, King     | 5                  |

## Conditions

A **Condition** is a temporary penalty on a Capability. Every Condition has a name and a Rating: the name describes its fictional manifestation (e.g. "sprained ankle" or "blown fuse"), and the Rating starts at the Consequence Rating. The Condition attaches to a Capability that matches the Miss card's suit and lowers that Capability's Rating by the Condition's Rating. Conditions on the same Capability stack.

Instead of introducing a new Condition, the GM may spend the Consequence Rating to **Advance** an existing one. Each point buys one of the following:

- Raise its Rating by 1.
- Add a **Recovery Requirement**: something that must narratively be true before the Condition can be recovered.
- Add a **Further Effect**: an extra mechanical impact, stated in full when it is introduced.

The GM cannot place a new Condition on a Capability already at 0 or below. Instead they Advance an existing Condition of that suit, place the Condition on another Capability, or introduce a Complication.

## Complications

A **Complication** is not attached to a Capability. It's a new fictional element in the story that makes the Players' goals harder, doing one or more of:

- Raising the Challenge Rating of related Challenges
- Posing 1 or more additional Challenges between the Entities and their goal
- Inflicting a Condition if left unaddressed

The Complication's form follows the Miss card's suit: the GM introduces a Complication that makes sense for the Domain mapped to the Capability of that suit. If the game has multiple sets of Capabilities with different Domains, the GM picks the Domain that makes the most sense. The GM may also choose to define a whole new mapping of suits to Domains for the express purpose of introducing Complications, particularly if the Entity Capabilities in their game are more narrow than broad.

!!! note "Complication suits in Rogue Frontier"
	In [Rogue Frontier](https://rogue-frontier.org/1.0/running-the-game/#complication-suits){target="_blank"}, Complications always use the broad Character Capability Domains, even when the Miss card came from a Ship Challenge. The narrow Ship suits decide which Component a Condition lands on, never a Complication's form.

A Complication has two dimensions: **Severity**, how much impact it has, and **Persistence**, how long it lasts. The GM has full latitude over what a Complication is in the fiction; the guidance below sets its mechanical weight.

### Severity

A Complication's Severity is **Minor**, **Moderate**, or **Major**, scaling the impact of any of the effects above:

| Severity | Challenge Rating increase | Challenges it poses    | Condition it inflicts |
| -------- | ------------------------- | ---------------------- | --------------------- |
| Minor    | +1 to +2                  | Uncertain to Difficult | Rating 1              |
| Moderate | +2 to +3                  | Difficult to Perilous  | Rating 2              |
| Major    | +3 to +4                  | Perilous to Impossible | Rating 3              |

### Persistence

A Complication's Persistence is **Scene**, **Ongoing**, or **Entrenched**:

- **Scene:** lasts one or two Scenes and then goes away on its own, even if the Players never deal with it. It is bound to the current moment and place.
- **Ongoing:** persists across Scenes and Sessions. It belongs to the larger environment the Entities are operating in, or to the mission they are pursuing, rather than to one spot. The Players can deal with it whenever they choose, or leave it behind by moving on.
- **Entrenched:** follows the Entities across locations and missions, so its effect travels with them. The GM also sets a narrative requirement, like a Condition's Recovery Requirement, that must be met before the Players can even attempt to remove it with a Challenge.

### Building a Complication

The GM builds a Complication from a pool of points equal to the Consequence Rating. Every Complication starts as a Minor Scene Complication, which costs 1 point. Each additional point raises it one step in one dimension: Severity (Minor → Moderate → Major) or Persistence (Scene → Ongoing → Entrenched). A Complication can rise no higher than Major Entrenched.

| Consequence Rating | Complication                                  |
| ------------------ | --------------------------------------------- |
| 1                  | Minor Scene                                   |
| 2                  | Minor Ongoing or Moderate Scene               |
| 3                  | Minor Entrenched, Moderate Ongoing, or Major Scene |
| 4                  | Moderate Entrenched or Major Ongoing          |
| 5                  | Major Entrenched                              |

Where a Rating allows more than one option, the GM chooses the one that fits the fiction.

### Advancing a Complication

Instead of introducing a new Complication, the GM may spend the Consequence Rating to **Advance** an existing one, using the same point-buy. Each point raises its Severity one step or its Persistence one step, up to Major Entrenched. The fiction escalates with it, and when a Complication becomes Entrenched the GM sets the narrative requirement that must be met before it can be removed.
