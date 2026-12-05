# Challenges

Every Challenge follows the [Core Mechanic](core-mechanic.md) with the following modifications based on the exact Challenge type. Adversity is optional: a game whose Entities have no Adversity Tracks ignores its awards.

## Critical Successes

In most Challenge types, a Critical Success grants an [Advantage](advantages.md). The number of cards drawn sets how many points the Player has to build it from its baseline as per [Improving an Advantage](advantages.md#improving-an-advantage):

| Challenge Rating | Advantage Points |
| ---------------- | ---------------- |
| Uncertain        | 0                |
| Challenging      | 1                |
| Risky            | 2                |
| Difficult        | 3                |
| Hard             | 4                |
| Perilous         | 5                |
| Desperate        | 6                |
| Nigh Impossible  | 7                |
| Impossible       | 8                |

Each Challenge type below notes where its Critical Success differs from the above.

## Individual Challenges

Both Capabilities come from a single Entity.

- **Consequences:** each Miss brings a Consequence, set by the suit and value of the card selected for it.
- **XP and Adversity:** the acting Entity gains 1 XP and marks 1 Adversity Track box for each Capability it Missed. These follow the Missed Capability, not the suit of the card selected for the Miss.

## Two Entity Challenges

The 2 Capabilities come from 2 different Entities a single Player controls, each supplying one. It otherwise runs like an Individual Challenge.

- **XP and Adversity:** go to the Missed Capability, on whichever Entity holds it.

!!! note "Two Entity Challenges in Rogue Frontier"
	In [Rogue Frontier](https://rogue-frontier.org/1.0/playing-the-game/#ship-challenges){target="_blank"}, a Ship Challenge is a Two Entity Challenge.

## Group Challenges

The 2 Capabilities, still of 2 different suits, come from Entities controlled by different Players, who select from a single shared pool. The Players choose which Entity supplies each Capability.

- **Challenge Rating:** rises by 1 for each Player past the first.
- **XP and Adversity:** go to the Entity whose Capability Missed, regardless of who drew.
- **Critical Success:** a single Advantage is created by either participating Entity, but not both.

## Single Suit Challenges

When only one Capability fits the narrative, the Challenge uses its suit and the other suit of the same color: clubs with spades, diamonds with hearts.

- The Player still selects 2 cards, one of each suit; each is a Hit at or below the single Capability's Rating that fit the narrative.
- **In a Group or Two Entity Challenge:** each Entity uses its own Rating for the Capability, and the GM assigns each Entity one of the 2 same-color suits randomly.

## Advantage Challenges

A Player draws to build an [Advantage](advantages.md). Choose its improvements from [Improving an Advantage](advantages.md#improving-an-advantage) to set the Challenge Rating. Each point spent raises the Challenge Rating 1 step above Uncertain.

- **Partial Success and Failure:** the Hurdle or Obstacle declaration decides. A Hurdle build creates the Advantage anyway; an Obstacle build creates it only on a Full or Critical Success. Miss cards are treated as normal either way.
- **Critical Success:** no second Advantage is created; instead the Player gains [Critical Success points](#critical-successes) to improve the Advantage being built, as per the [Improving an Advantage](advantages.md#improving-an-advantage) rules.

## Condition Recovery Challenges

A Player draws to remove or reduce a [Condition](consequences.md#conditions). Conditions do not fade on their own; this Challenge is how they are cleared. A Player may attempt it on their own Entity or another's, and any Recovery Requirements must be met first.

The Condition's Rating sets the Challenge Rating, 1 step harder for each point starting at Uncertain (Draw 10) for a Condition Rating of 1. The GM may raise it further when circumstances make recovery harder.

- **Full Success:** the Condition is removed.
- **Partial Success:** the Condition's Rating drops by 1, and a Rating 1 Condition is removed. No Consequence, no XP, and no Adversity.
- **Failure:** the GM either leaves the Condition unchanged, or drops its Rating by 1 and spends a Miss card on 1 Complication, never a Condition. The recovering Entity gains 1 XP and marks 1 Adversity Track box for the Capability that Missed.

!!! note "Condition Recovery in Rogue Frontier"
	In [Rogue Frontier](https://rogue-frontier.org/1.0/playing-the-game/#automatic-condition-recovery){target="_blank"}, at the start of each Session a Player may remove a single Rating 1 Condition from an Entity for free.
