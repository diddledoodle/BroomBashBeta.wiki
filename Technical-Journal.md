# Technical Journal

## **September 19, 2019 - Michael Hodge**

## **Flight**:

For the flight system, I created a script called PlayerController.cs to handle all of the flight code so we have room to add more features that need direct access to the flight system. The current flight system utilizes quick, simple vector math to calculate direction and rotation on the x and y axes. The z-axis rotation is faked to avoid having to incorporate that into the calculations to keep it simpler while having the same effect at the cost of the designers having to assign a mesh in the player prefab.

## **Quest System**:

The quest system is just a base for what will be expanded on in the future. It consists of a quest manager that keeps track of individual quests throughout the scene and also the time left, time added for each completed quest, as well as quest difficulty distances. Each individual quest keeps track of its own difficulty based on distance and reports back to the quest manager when requested for the current difficulty.

## **Player UI**:

The player UI is the user interface that the player sees throughout gameplay. Currently implemented is a mini-map that follows the player around from a top-down, orthographic perspective and can rotate with the player by the simple check of a boolean variable in the inspector. There is also a timer in the top that tells the player how long they have that is retrieved from the quest manager.