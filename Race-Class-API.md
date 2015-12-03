Race class is a Serializable class which extends Template and contains variables pertaining to a race.

Race constructor contains: **String name** (the name of the ability), **int unitAmount** (amount of units that ability adds), **String type** (the type of the effect), **String effect** (name of the effect of the ability), **String effectReq** ( the requirement for the effect to take place), **String condition** (the condition which the effectReq must fulfil).

all these variable are not predefined. They will be defined wile creating multiple objects of Rase class.

Race class has one string method created fro debugging purposes. It returns the string that contain elements (name, unitAmount, effect, effectReq) from the Race object

There are additional constructors crated for the Race class that should be implemented in later stage of the game, not they are commented out and has no functionality. 