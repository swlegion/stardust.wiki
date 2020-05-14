[Star Wars Legion][1] is an involved table-top miniatures game with lots of ownership granted to a player:

* List-building
* Selecting optimal table sides and battle cards
* Deployment
* Tactics

One thing that potentially differentiates a game on [Tabletop Simulator][2] from IRL (in real life) is the ability to add more contextual information and varying degrees of automation to make harder tasks easier and to make easier tasks trivial. One example is the ability to automatically "pick up" all order tokens at the end of the round - it's pretty indisputable this isn't part of the game and automating that task is beneficial for everyone.

That being said, there is going to be disagreement on exactly what constitutes a player agency decision - for example, should we warn or give a much more apparent indication of moving within the range of a _standby_-able unit or within the range of an objective? This wiki page hopes to better constitute that discussion.

## Non-Skill Routines

**Decision**: Automate where possible

When something is constituted as "non-skill", that means there is no player agency involved at all in how to do something. Where possible, we should provide automation to remove or significantly reduce the amount of effort needed.

Examples include (but are not limited to):

* Shuffling cards
* Collecting all order tokens and green tokens at the end of the round

## Mandatory Actions

**Decision**: Automatically give contextual help or hints where possible

When something is constituted as "mandatory" (i.e. you _must_ do X), but requires player input, we should try to offer contextual help/hints, and instruct the user to do something (or link to the appropriate part of the rule-book for details), but we do _not enforce game state_ - that would not only complicate the mod, but it would decrease the ability to make player and judge calls that alter game state, and custom scenarios/homebrew that do not follow the standard game rules.

Examples include (but are not limited to):

* Enforcing legal list building requirements
* Setting up objectives/conditions at the start of a game
* Remembering to assign a _Bounty_ token

## Low-Skill Actions

**Decision**: Give contextual help or hints _when prompted_ by the player.

Low, or _objective_-skill (e.g. where there is an objectively "correct" result, or at least a guarantee of a result getting the intended affect) actions are more complicated. These are actions or tasks where you are trying to guarantee a result, and in IRL scenarios would likely ask your opponent. In the cases, where possible, we will offer contextual help or hints when the player _asks_ for help.

In general, we should seek to _speed up gameplay_, but not _impact_ gameplay.

Examples include (but are not limited to):

* Performing a valid move (distance-wise, not accounting for terrain/vehicles)
* Getting within/exact/outside of range X of another unit or token
* Checking LOS to/from a unit to another unit
* Provide automatic or guided coherence 

## High-Skill Actions

**Decision**: Do not assist.

Any high-skill, subjective, or gameplay mechanic that does not rely on a guaranteed result is considered out of bounds of the mod to do or offer assistance. We don't want to automatically play the game for you, or to impact how you play the game aside from the tools you'd normally have available.

Examples include (but are not limited to):

* Hinting what unit to activate or attack (based on a heuristic or otherwise).
* Automatically re-rolling dice or offering live statistics on dice probabilities.

### Addendum: Practice Mode

One addendum is we could add a future _Practice_ mode, which enables, for non-competitive events or practice games, a series of enhanced assists for improving your game or learning the gamer better. When this mode is enabled (and it should be obvious to all players), we do not need to abide by the agency restrictions above.

[1]: https://www.fantasyflightgames.com/en/products/star-wars-legion/
[2]: https://store.steampowered.com/app/286160/Tabletop_Simulator/
