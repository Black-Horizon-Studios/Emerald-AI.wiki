# Setting up an AI's Sheath-able Weapons
Emerald AI features a built-in system that allows an AI to have sheath-able weapons through Animation Events and the game objects attached to their bones. This makes it possible for an AI to have more believable non-combat animation and to show an AI pulling out and putting away their weapons.

![](https://i.imgur.com/tCYVFTR.gif)

## Step 1
First, you will need to go to the Animation>Combat tab and enable Use Equip Animations.

![](https://i.imgur.com/EnN9NHp.png)

## Step 2
Once you have enabled the Use Equip Animation, two additional animation slots will become available. Apply your Equip animation (Pulling the out) to the Equip animation slot and the Unequip animation (Putting the weapon away) to the Unequip animation slot.

![](https://i.imgur.com/L9Rv6q6.png)

## Step 3
Go to the AI's Settings>Items to assign your Sheathed or Holstered Weapon and your Held Hand Weapon.

![](https://i.imgur.com/lcNPK6K.png)

Your Sheathed or Holstered Weapon should be enabled and parented somewhere on your AI's bone transforms such as their back or side. Ensure that you assign this to the Holstered or Sheathed Weapon Object slot.

![](https://i.imgur.com/gppmahM.png)

The Held Weapon Object should be attached to your AI's hand bone transform so that the weapon object follows an AI's animation. This is the object that the AI will use its combat weapon. Note: Every model is different so it is important that the weapon object is placed on the hand bone transform or it will not properly follow an AI's animations. Ensure that you assign this to the Held Weapon Object slot.

![](https://i.imgur.com/JsGUHJf.png) 

## Step 5
