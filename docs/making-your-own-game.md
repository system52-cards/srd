# Making Your Own Game

System 52 is designed to be a flexible engine that powers games across genres. [Rogue Frontier](https://rogue-frontier.org/1.0/){target="_blank"} shows how the system can build a sci-fi game about a crew and their spaceship. A standard fantasy game might ditch the ship and swap Upbringings for Species allowing Elf, Dwarf, Human and Halfling Characters. A superhero game might give each Character 2 sets of Capabilities, one for the mask and one for the civilian identity, with the Scene deciding which set is in play.

This page walks you through the decisions you need to make to take the System 52 engine and make your own game with it.

## Designing Entities

Entities are what the Players control and thus a foundational decision for your game.

### Define Entities

In most games a Player will control at least 1 Entity which is their character. For many games, this will be the only Entity. But other games might include vehicles, organizations, bases or more as additional Entities. These may belong to a single Player or be shared by the whole table.

!!! note "Entities in Rogue Frontier"
	In [Rogue Frontier](https://rogue-frontier.org/1.0/character-creation/){target="_blank"}, each Player has a Character Entity they control exclusively and a shared Ship Entity they control together.

An Entity:

- Holds Capabilities
- Takes Conditions on its Capabilities
- Earns XP from Misses on its Capabilities
- Spends that XP on advancement, as designed by the game
- Optionally banks Adversity Points in its Adversity Tracks
- Spends those Adversity Points to fuel powerful Abilities

### Define Capabilities

Once you've defined an Entity, you then need to decide on its Capabilities. You need to determine:

- The number of Capabilities it has
- Which of its Entity type's 4 [Domains](entities-and-capabilities.md#domains) it falls under, and so which suit it carries
- Starting Capability Ratings
- Where XP from Misses on that Capability is stored
- How (or if) Players can advance the Rating of the Capability

A Capability must be able to take a Condition. A game element that uses suits and values but cannot take a Condition is not a Capability.

#### Number of Capabilities

Most commonly, an Entity will have one Capability in each Domain/suit. This covers the standard case of a character with something like Strength (♣ clubs), Dexterity (♦ diamonds), Intelligence (♠ spades) and Charisma (♥ hearts), each with its own Rating. But Entities are not limited to one Capability per Domain. A character Entity might instead have the Domains of Defense (♣ clubs), Artifice (♦ diamonds), Attack (♠ spades) and Magic (♥ hearts), and hold both a Melee Attack Capability and a Ranged Attack Capability under ♠ spades.

!!! note "Capabilities in Rogue Frontier"
	Characters in [Rogue Frontier](https://rogue-frontier.org/1.0/ship-fitting/#ship-capabilities-and-components){target="_blank"} have 4 Capabilities, one per suit. But Ship Capabilities are defined as Components and a Ship can have multiple of the same suit. For example, a Laser Cannon and a Railgun are both ♠ Spades Offense Components, and a Ship may mount both.

### Starting Ratings and Power Level

Each point of a Capability's Rating makes 1 more card of its suit a Hit. Starting Ratings decide how competent Entities feel from the first draw, and where they sit against the Challenge Ratings the GM will pose.

Decide how Players assign their starting Ratings: a fixed array, a point-buy budget, or grants from origins your game defines. A Rating of King makes every card of its suit a Hit, so the closer starting Ratings sit to King, the less room advancement has to matter.

!!! abstract "Design Note: Capability spread"
	Every Challenge selects 2 cards, so a weak Capability taxes every action it pairs into. The spread across an Entity's Capabilities shapes play as much as its best number.

This [spreadsheet](https://docs.google.com/spreadsheets/d/1LSRiUVhxCjlhJkEnoEk-3iNZqr7ios1Aoz8eHYYoG7Y) shows the odds of a Full Success and a Partial Success for every combination of Capability Rating and Challenge Rating. Use it to check how competent a given starting Rating will actually feel in play.

!!! note "Starting Ratings in Rogue Frontier"
	In [Rogue Frontier](https://rogue-frontier.org/1.0/character-creation/#character-capabilities){target="_blank"}, a Rating of 3 is average for ordinary people. Starting Characters are well above average, assigning the fixed array 8, 6, 4, 3 across their 4 Capabilities.

### Dealing with Capabilities below 0

Conditions stack and subtract from a Capability's Rating, so enough of them can push it to 0 or below. The engine does not fix what a Capability there can do. That is your game's call, and it may even differ by kind of Entity. A game could let the Capability keep drawing at a penalty, floor the Rating at 1, or lock the Capability until it recovers.

!!! note "Capabilities below 0 in Rogue Frontier"
	In [Rogue Frontier](https://rogue-frontier.org/1.0/running-the-game/#capability-ratings-below-1){target="_blank"}, each of a Character's 4 Capabilities is a whole suit, so a Capability at 0 or below means no card of that suit can Hit: the Capability still draws, and every card selected for it counts as a Miss. A Ship handles its Components differently.

### Advancement

An Entity earns XP from Misses. Decide where each kind of Entity stores it: a single pool, a pool per Capability, or another grouping such as one pool per suit.

Then decide how a Player raises a Capability's Rating, or whether they can at all. If XP is the currency for raising Ratings, the engine suggests a cost of the current Rating + 1.

!!! note "Advancement in Rogue Frontier"
	In [Rogue Frontier](https://rogue-frontier.org/1.0/advancement/#spending-xp){target="_blank"}, a Character keeps a separate XP pool for each of their 4 Capabilities. Ratings advance at the suggested cost, paid from that Capability's pool. So raising ♠ Spades from 6 to 7 costs 7 ♠ Spades XP.

	A Ship's XP goes into a single shared pool, and a Miss on any Component feeds it. That XP does not raise Component Ratings, however. It is spent to raise the Ship's Fit Maximums, the budget of space and power each suit's Components can draw on, making room for bigger Components.

#### Alternate Upgrade Paths

Raising Capability Ratings with XP is only the default approach suggested by System 52. Games can offer other ways to upgrade Ratings and may define new ways to use XP.

!!! note "Upgrade paths in Rogue Frontier"
	[Rogue Frontier](https://rogue-frontier.org/1.0/advancement/#upgrading-your-ship){target="_blank"} adds Qualities which are Abilities bought with the XP of a matching suit. Its Ships upgrade their Capabilities by a path all their own: instead of raising a Component's Rating, the Ship swaps in better Components bought with Loot, a wealth currency earned on missions.

### Adversity

#### Adversity Tracks

Adversity is optional, and a game may give its Entities no Adversity Tracks at all. If your game uses it, decide how many Adversity Tracks each kind of Entity carries and which track a Miss fills: one track per Capability, a single shared track, or something else entirely.

#### Abilities Fueled by Adversity

The engine gives Adversity one job: a full track (5 banked Misses) is spent all at once to fuel an Ability. Your game defines the Abilities that use this as fuel. We'll go into ideas for creating Abilities in the following section, but one that spends an Adversity Track to trigger should be extraordinary. The Adversity Track is a means of building slowly to a big reward.

!!! abstract "Design Note: Worth the price"
	Make the Ability worth the price: it should flip a disaster, not dodge a single Consequence.

!!! note "Special Moves in Rogue Frontier"
	In [Rogue Frontier](https://rogue-frontier.org/1.0/advancement/#special-moves){target="_blank"}, these Abilities are called Special Moves, and they come from three sources. A Character's Upbringing grants one, tied to the Adversity Track of the Character Capability of the same suit. A Ship's Class grants two, both fueled by the Ship's single shared track. And every Quality grants one at Level 5, the capstone to its advancement.

### Other Abilities

Abilities are everything a game grants its Entities beyond their Capabilities: powers, feats, spells, NPC companions, gear, etc. The effect types below apply to Adversity-fueled Abilities too.

!!! note "Abilities in Rogue Frontier"
	In [Rogue Frontier](https://rogue-frontier.org/1.0/qualities/){target="_blank"}, Qualities are game-specific Abilities. Each Quality has 5 levels, bought with the XP of its matching suit. Each level grants a new Ability with Level 5 granting the Quality's Special Move.

Your game can invent any Abilities you need. These are the common types to consider. Each section names the dials particular to its effect. The universal dials gathered below, such as how often an Ability can be used, apply to every effect.

We will provide a method for sizing and balancing Abilities against each other in a following section.

#### Capability Rating Bonus

**Effect:** Raise a Capability Rating broadly or in a narrower fictional context.

The bonus adds to the Capability's Rating while it applies. A Rating of 4 with a +2 bonus counts as 6. Nothing else changes, which makes this the simplest Ability in the list. Two dials set its power: size and breadth.

Increasing size means better odds on a Challenge draw using the Capability. Each point of bonus makes 1 more card value a Hit.

Breadth is how often the bonus applies. A general bonus on a Capability will be in play frequently, while a bonus on that Capability only in a narrower fictional context will be in play less frequently.

#### Extra Cards

**Effect:** Draw more cards in a defined situation.

The Player draws the extra cards in addition to those the Challenge Rating grants, and then selects from the bigger draw as normal. An extra card is not tied to either Capability, so it can supply a Hit to whichever Capability needs one.

Two dials set its power: how many extra cards, and how broad the trigger.

Each extra card increases the chance of a Hit, so the count scales the power directly.

The trigger decides how often the extra cards get drawn. Triggers that fire under narrower circumstances make the Ability less powerful than ones that fire more frequently.

#### Held Cards

**Effect:** Hold cards in a side-deck and play them into later Challenges.

The Ability lets the Player take cards from the main deck and hold them in a side-deck. Later, during a Challenge, the Player may add side-deck cards to their draw and select them like any other card.

To design the Ability, decide when and how the cards get drawn into the side-deck. This could happen at the start of a Session, or on a narrative trigger. Decide too whether the Player holds exactly what they draw, or draws more and keeps the best of them, such as draw 4 and keep 2. Keeping the best makes the side-deck far stronger, because only useful cards make the cut. Then decide how many cards the side-deck holds, and when unused cards return to the main deck.

A held card is a known card, so the gamble happens when the side-deck is drawn into, not when a card is spent. A drawn card will Hit a given Capability only if it is of that Capability's suit with a value at or below its Rating. Even a card that cannot Hit can soften a Miss: when every Miss card in the draw is high, playing a held low card lets the Player select it as the Miss, lowering the Consequence Rating.

Knowledge, timing, and Miss control together make held cards one of the stronger effects on this list.

#### Redraw

**Effect:** Throw back the whole draw and draw again.

A redraw is powerful when used at the right moment: spent on a Failure, it replaces the whole result with a fresh set of odds.

With a redraw, the only dials to tune are frequency and trigger: how often the Character gets to use the Ability and whether it is limited to certain situations.

#### Suit Conversion

**Effect:** Change the suit of a card after the draw but before the selection.

A conversion can change a Miss card to a Hit if its value is at or below the Rating of its new suit's Capability.

When designing a conversion, you have the following three dials.

##### Which cards can change?

An Ability may convert:

- Any card
- Only cards of one suit
- Only cards of certain values

The list runs from most powerful to least. The fewer cards that qualify, the more often the Player finds nothing in the draw to convert.

A one suit conversion is also sensitive to which Challenges it appears in. A suit the Challenge is already using has few useful cards left in a bad draw, because most of them would have been Hits on their own. So when picking the conversion suit, think about which suits the Ability's Challenges will usually involve.

##### What suit do they become?

The new suit is usually fixed, tying the Ability to one Capability. A free choice is far stronger, because the conversion can help either Capability in a Challenge.

##### When can it be used?

Next, decide how often the Ability can be used and how many cards it converts.

It could be always available with a fictional trigger, limited to a count such as once per Session, or fueled by a cost such as a full Adversity Track.

Converting one card in the current Challenge is the baseline. The Ability could also stretch further, converting a card in every Challenge for the rest of the Scene. Or more powerful still, a blanket conversion treats every qualifying card as the new suit.

The more generous each answer, the more powerful the conversion Ability becomes.

#### Advantage Builder

**Effect:** Grant a pool of points that builds an Advantage directly, skipping the Advantage Challenge.

Use the pricing from [Improving an Advantage](advantages.md#improving-an-advantage) and provide a pool of points to spend on one or more Advantages. Each point of Advantage Rating grants 1 extra card when spent, so the odds are the same as for Extra Cards.

The dials are the size of the pool, how it refreshes, and what the Advantages represent fictionally. Tying the allowed Advantages to the Ability's fiction narrows their utility and keeps the pool from becoming a universal toolkit.

#### Condition Relief

**Effect:** Ignore or remove a Condition.

A Condition point reduces a Capability's Rating by 1, so removing 1 point has the same odds as a +1 Capability Rating bonus.

Decide whether the Ability ignores the Condition for some duration: Challenge, Scene or Session. For a more powerful Ability, it may remove the Condition entirely.

#### Narrative Effects

**Effect:** Change the fiction directly or grant a non-mechanical ability.

Abilities can give Entities the fictional justification to do things others cannot, but which do not change anything in a Challenge. Being able to see in the dark or fly changes what an Entity can attempt without touching a single card.

Some Abilities may also give Players much more narrative control. An Ability might allow a Player to introduce a helpful NPC into the Scene, or to state that their Entity just escapes a dangerous situation.

These have no odds to measure. Judge one by what it displaces: an escape to safety replaces every Challenge the escape would have taken. The broader the fiction an effect can rewrite, the more it is worth and the harder it is to compare against anything else, so gate these well.

#### Automatic Success

**Effect:** Skip the draw entirely.

The strongest effect a single Challenge can have is to grant an automatic success. It does not move the odds, it deletes them, and with them everything a draw could have produced, including the Misses that pay XP and Adversity. If you are going to add this to your game, make it a deliberate choice, as this removes a lot of the drama that comes from the uncertainty of a draw, and make it expensive or rare.

#### Balancing

An Ability's power comes from a handful of dials: how big the effect is, how broadly it applies, how often it fires, how long it lasts, and what it costs. Any good game will need to balance its Abilities against one another by tuning those dials. One way to compare them is to score their effects on a common scale. We offer such a scale in the following paragraphs. Please note these are approximations of the true odds, built as a relatively simple guide rather than an exhaustive analytical model.

Think of a Challenge's outcome as a scale: a Failure is 0, a Partial Success is 10 steps up, and a Full Success is 20 steps up. We call this scale 0 to 20 the **power score scale**, and we'll place each Ability's effect somewhere along it. Conveniently, drawing an extra card ends up being about a 1 on this scale. So, drawing 10 extra cards should almost always be enough to take a Failure to a Partial Success. And drawing 20 extra cards should almost always be enough to take a Failure to a Full Success.

The impact of Ability effects change with the Challenge Rating and Capability Ratings, so for this scale to be grounded in odds we need to fix the Challenge: the scale assumes an example Challenge of Risky (draw 8), with Capability Ratings of 6 and 4.

You can see the full odds for every combination of Capability Rating and Challenge Rating in this [spreadsheet](https://docs.google.com/spreadsheets/d/1LSRiUVhxCjlhJkEnoEk-3iNZqr7ios1Aoz8eHYYoG7Y).

An effect's **power score** is a measure of how much one use impacts the outcome of one Challenge. So the power score does not take into account how frequently an Ability can be used. We cover that in [Duration and Frequency](#duration-and-frequency).

##### Scoring a Capability Rating Bonus

**Power score:** About 0.8 per point of bonus on the Rating of 4, and about 0.6 on the Rating of 6: the higher the Rating, the less often 1 more possible Hit card changes the outcome.

!!! abstract "Design Note: Bonuses past King"
	A Capability Rating bonus has diminishing returns as Capability Ratings increase. Each bonus point is worth less than the last as the Rating climbs, from about 1.1 at a Rating of 2 down to about 0.2 for the point that reaches King, where every card of the suit is already a Hit. Past King the trend inverts. The engine converts each point over into 1 extra card, as defined in [Entities and Capabilities](entities-and-capabilities.md), so each overflow point scores the same as an extra card: about 1.

##### Scoring Extra Cards

**Power score:** About 1 per card, the unit of the scale. An extra card is a little more than a +1 Capability Rating bonus because the card can help either Capability. Drawing 1 more card is the same as lowering the Challenge Rating 1 step, and it is mechanically the same as spending a 1 point Advantage.

##### Scoring Held Cards

**Power score:** 10 when the held card turns a Miss to a Hit (which is the first milestone on the power score scale). The real variable for a held card Ability is how frequently the Player holds a card of the right suit and low enough to do so. A random single card scores about a 2 in our example Challenge because it's unlikely to be a Hit. An Ability that allows the Player to pick 2 cards and select 1 provides a potential Hit card about a third of the time (it scores about 3.5). An Ability that banks a card that already Hit guarantees another Hit, so that would be worth the full 10.

##### Scoring a Redraw

**Power score:** About 11.5 when spent on a failing draw, the highest score here short of automatic success: better than a guaranteed 10, because about a third of the time the fresh draw climbs the full 20.

##### Scoring a Suit Conversion

**Power score:** In our example Challenge, an any-card conversion is about a 9.5 for the Rating of 6, and about an 8.5 for the Rating of 4. A conversion for the higher Rating lands more often, because more cards qualify. The power score falls as the source narrows: about 7 limited to one suit from outside the Challenge (for the Rating of 6), and about 3.5 for a suit the Challenge is already using, whose useful cards would mostly have been Hits on their own already.

##### Scoring an Advantage Builder

**Power score:** About 1 per Advantage point, the same as the extra card it grants when spent.

##### Scoring Condition Relief

**Power score:** The same as a Capability Rating bonus, since removing or ignoring a 1 point Condition increases the Capability Rating by 1.

##### Scoring Narrative Effects and Automatic Success

Narrative effects can't really be placed on the power score scale because of how wide a range of Abilities they can create. If it's possible to map your Ability to one of the effects above, that's the easiest way to get an approximate power score for it.

An automatic success is the top of our scale at 20 (assuming it's used on a Failure).

!!! note "Automatic success in Rogue Frontier"
	[Rogue Frontier](https://rogue-frontier.org/1.0/qualities/){target="_blank"} has no automatic success Abilities. Every Ability in the game modifies a draw instead of replacing one. That is a design stance of the game, not a rule of the engine.

##### Duration and Frequency

The power scores above measure 1 use of an effect in 1 Challenge. To measure an Ability's actual game impact, you also need to determine how often it gets used.

Figure out how many Challenges a typical Entity is likely to perform in a given Session. Then take a guess at how many of those Challenges the Ability will be used in.

You've now got a factor to apply to the effect's power score. The result is its **frequency-adjusted power score**: what the Ability delivers over a Session, and the number to compare Abilities on. For example, in a game averaging about 10 Challenges per Entity per Session:

- An always-on effect applies in all 10, so multiply its power score by 10.
- An effect in play every other Challenge multiplies by 5.
- An effect in play about once per Session multiplies by 1.
- An effect whose trigger comes up about every other Session multiplies by 0.5.

Some guidance for determining frequency:

- For a passive effect, how often will the fiction make the effect useful? The Player does not choose when it applies, your world does.
- For a triggered effect, the frequency is its clock or fuel as well as how common the fiction will make it useful.
- For an effect that lasts longer than 1 Challenge, also count the Challenges each use covers. A Scene will be a couple Challenges, and a whole Session will be more.

#### The Dials

Balancing an Ability means tuning its dials until the frequency-adjusted power score for its effect matches what it costs, and matches what the game's other Abilities deliver at the same price. You have seen each of these dials at work in the effects above. Here they are consolidated for reference:

- **Purchase price.** What is spent to acquire it. XP, in-game currency, etc.
- **Fuel.** A resource spent per use, such as a full Adversity Track or an in-game currency. Fuel may also represent frequency if it accrues over time.
- **Frequency.** The pace at which the Ability may be used. Pace with fuel, or use limits like once a Scene or Session.
- **Scale.** The size of the effect: how many cards, how many points, how big the bonus.
- **Breadth.** Whether it applies generally or only in more narrow fictional situations.
- **Duration.** How long each use lasts: 1 Challenge, a Scene, a Session, or longer.
- **Requirements.** Gates to take it at all, such as a Capability Rating minimum. Requirements save the strongest Abilities for later in an Entity's advancement, out of a starting Entity's reach.
- **Counterweights.** A built-in penalty as part of the payment, such as a bonus that becomes a penalty in the opposite situation, or a cost that lands after the effect ends.

!!! note "Balancing in Rogue Frontier"
	In [Rogue Frontier](https://rogue-frontier.org/1.0/qualities/celebrity/){target="_blank"}, the Celebrity's Familiar Face grants +1 ♥ Hearts with any NPC from a civilized Solar System. Per use, that is a +1 Capability Rating bonus, worth about 0.8. For frequency: a Character has 4 Capabilities and every Challenge uses 2 of them, so each Capability is in play in about half of all Challenges. At an assumed rate of 10 Challenges per Session, that is 5 Challenges per Session it will be used. 0.8 × 5 is a frequency-adjusted power score of 4.

	The Pilot's Leaf on the Wind allows 1 redraw per Session in a piloting Challenge. Its power score is about 11.5 per use. For frequency: the clock says once per Session, but the trigger is narrower than the clock. Piloting is Ship action, about a third of a typical Session, and some Sessions never offer a piloting draw worth redrawing. So multiply by 0.5, for a frequency-adjusted power score of about 6. Piloting Challenges also run high stakes, so each step recovered is worth a bit more than the scale's average: call it 6 to 8.

	Rogue Frontier recognizes this power difference by making Leaf on the Wind a Level 2 Quality Ability, and Familiar Face a Level 1.

	The Carouser's Charmer combines all three: a power score, a duration, and a frequency. For the rest of a Scene, the Carouser may treat any ♣ Clubs card as ♥ Hearts. As a one suit conversion, its power score is about 7.4. A Player will trigger it in a Scene with a heavy social emphasis, so we'll assume it's used in 3 Challenges, delivering about 22 per use. But its fuel is a full ♥ Hearts Adversity Track, which fills about once every 2 Sessions, so multiply by 0.5. That comes to a frequency-adjusted power score of about 11, the strongest of the three examples, which fits its price as Charmer is a Level 5 Special Move.

## Defining the World

With your Entities defined, you can now decide what opponents and predicaments they will face, and how play itself is structured.

### Designing Challenges

In System 52, the GM never draws. Everything that opposes the Entities, from a locked vault to a pirate boarding party, acts through the Challenges it poses. The Challenge Rating measures how hard it is to overcome, and Consequences and Complications are how it hits back.

The Challenge Rating represents how hard it is for your Players to score a Hit on an adversary. You decide what scoring a Hit means.

An adversary might be defeated with one Hit. Alternatively, it might have a number of Hit Points, and scoring a Partial Success reduces that by 1 while a Full Success reduces it by 2. Or an adversary may have its own Rating for each suit, hearts representing its emotional health and clubs its physical condition. System 52 makes no statements about what a Hit means in your game.

!!! note "Adversaries in Rogue Frontier"
	In [Rogue Frontier](https://rogue-frontier.org/1.0/running-the-game/#hurdles-and-obstacles){target="_blank"}, most adversaries are Obstacles and are vanquished with one Hit. Some tougher adversaries have a tag like `+armor` or `+hidden` which must be resolved first, meaning it takes two Hits to defeat them. Some adversaries are Hurdles and are resolved in one Challenge, even if it's a Failure with no Hits.

System 52 does give guidance for how to scale Conditions and Complications in [Consequence Rating](consequences.md#consequence-rating). But you may reduce or increase these to make your game more or less challenging for the Players.

### New Challenge Types

Every Challenge type in the engine is the Core Mechanic with changes across five axes:

- Which Entity or Entities supply the two Capabilities
- How the Challenge Rating is set
- What a Critical Success yields
- Where XP and Adversity land
- What a Miss brings

When designing your game, see if you can build your subsystems (a chase, a heist, a duel, a crafting system, etc.) using the engine's built-in [Challenge types](challenges.md). If you find you need something else, define it by its differences in one or more of those five axes. A Challenge that changes the number of cards selected, or replaces the three outcomes (Failure, Partial Success, Full Success), is a change to the system and not an application of it.

### Structure of Play

System 52 measures play in two units: Scenes and Sessions. A **Scene** is a continuous block of storytelling in one specific window of time, like a scene in a movie or TV show. It begins when the GM frames the situation and ends when that action resolves or the Characters move on. A **Session** is a single sitting at the table, a real-world unit. Since Complication Scope and Advantage expiry hang on these units, your game must include them as well.

System 52 does not have a more granular unit of a "turn", but your game may choose to introduce turns and turn order. The engine supports turn order or free-flowing Scenes alike. The only rule that branches on the choice is when a Fleeting Advantage expires, and [Advantages](advantages.md) defines it for both cases.

### Handling Condition Recovery

The engine clears Conditions only through Condition Recovery Challenges. You may choose to make your game more forgiving by providing other methods of Condition Recovery, in addition.

!!! note "Condition Recovery in Rogue Frontier"
	[Rogue Frontier](https://rogue-frontier.org/1.0/playing-the-game/#automatic-condition-recovery){target="_blank"} is slightly more forgiving than core System 52. Players may remove a single Rating 1 Condition from their Character Entity for free at the start of each Session, so small scrapes do not pile up.
