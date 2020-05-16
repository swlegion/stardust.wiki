Stardust uses a variety of projected user interfaces to make playing the game easier.

> 🚧 _This feature is currently in active development_

> ❗ The effects of saving and re-loading the game during UI interaction is currently unknown.

## Unit Leader

Selecting a _unit leader_ shows a floating UI menu of options for the unit:

> 🚧 _These names are temporary_

* **Threat**: Show what units might _threaten_ this model. Will auto re-compute during _Move_.
* **Move**: Show options for moving and cohesion of the unit.
* **Attack**: Show what units this unit can attack, including LOS.

### Threat

Toggles "_threatened_"-mode for this unit. When enabled:

* The range of the _closest_ mini in all enemy units is displayed floating above their head.
* Additionally, the range of the _unit leader_ of all enemy units is displayed floating above.
* Whether an enemy unit has LOS to your unit is displayed floating above their head.

_Threatened_-mode can be left on while moving, and will automatically re-compute.

### Move

Toggles "_movement_"-mode for this unit. When enabled:

* Additional UI is projected above the unit leader with additional options:
  * Speed **1** | **2** : Changes the range of movement.
  * **Ruler**: Toggles on/off moving the movement ruler to enforce valid moves.
  * **Cohesion**: Toggles _cohesion_-mode. The unit leader is frozen and non-leaders are unfrozen.
  * **Cancel**: Cancels the movement (effectively "undo"), moving all miniatures back if needed.
* A circle is projected to show the maximum range of movement
* Non unit-leaders are temporarily replaced with "ghost" miniatures that cannot be moved.

### Attack

Toggles "_attack_"-mode for this unit.

> 🚧 _WIP_

