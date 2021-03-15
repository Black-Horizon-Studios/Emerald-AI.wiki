# Using Location Based Damage
Version 2.4.2 adds Location Based Damage (LBD) which allows colliders within an AI to receive damage and have customizable damage multipliers, such as headshot doing more damage than hits to limbs. This is all done via a separate component, along with an easy to use editor, that will automatically get all colliders within an AI and allow you to customize the damage multiplier for each one. Accurate impact effects, based on the normal of the hit collider, are also possible with included easy to use API. To add LBD to an AI, please refer to the guide below.

## Step 1
Select the AI you would like to add LBD to and add a LocationBasedDamage script by dragging said script onto the AI object or by using the Add Component button at the bottom of the AI within the inspector.

![](https://i.imgur.com/a7237nm.png)

## Step 2
Ensure that your AI has been setup through the Unity Ragdoll Wizard, or a 3rd Party ragdoll tool, so that there are colliders generated for each main bone transform within your AI. Press the Get Colliders button within the LBD editor to automatically get all colliders within the AI. 

![](https://i.imgur.com/XKAoJte.gif)

## Step 3
