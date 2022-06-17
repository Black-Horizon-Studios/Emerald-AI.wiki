# Using the Target Position Modifier
The Target Position Modifier component modifies the height of non-AI targets and player targets allowing AI agents to target a modified position instead of using the model's center position. This is helpful if you find an AI targeting their target incorrectly. This is especially useful for targets who have a center position near the base of the model.

**Note: Version 3.0 of Emerald AI is required to use this feature.**

![](![](https://i.imgur.com/251xlRE.png))

## Step 1
First, you will need to add the TargetPositionModifier component to the desired object or player. You can do this by selecting the object, pressing the Add Component button, and typing in TargetPositionModifier. 

![](https://i.imgur.com/xMUz8Ss.png)

Selecting the script will add it to your object.

![](![](https://i.imgur.com/KodS03a.png))

## Step 2
When assigning the TargetPositionModifier component to your object for the first time, the default position will be placed at the object's center position, which will likely be too low as shown below.

![](https://i.imgur.com/wFw5rmI.png)

You can now freely modify the position's height and scale of the visual indicator. All Emerald AI agents will automatically aim at this point instead of the object's center position. 

**Note: Ensure that the gizmo does not go into the ground or this could make a target undetectable to AI.**

![](https://i.imgur.com/a9SCGjJ.gif)
