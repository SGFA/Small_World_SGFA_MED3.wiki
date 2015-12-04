# Pair Class API

This serializable class represents both what the game rules refer to as a 'combo' - that is, a combination of an ability and a race - but also the two combos a player has at any times. A player has an active combo and a combo that is in decline. These are stored in the array of pairs called pair, with the active combo stored in index [0] and the inactive combo stored in index [1].

## Notable methods
| Method        | Description |
| ------------- |-------------|
|set(Race race, Ability ability)    | Sets the race and ability of a player's active race. <br>| 