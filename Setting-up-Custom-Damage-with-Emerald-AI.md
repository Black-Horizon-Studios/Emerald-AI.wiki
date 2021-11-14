# Setting up Custom Damage with Emerald AI
Adding support for damaging custom character controllers or health systems it entirely possible with Emerald AI. However, this requires some basic programming knowledge as users need to know where and how to add custom damage calls through custom functions.

This is broken down into two sections.

## Damaging an AI
In order for a custom character controller to damage Emerald AI agents, you will need to add some custom code as Emerald AI cannot just magically detect custom code and damage it.

Where the character controller’s weapon script gets a reference to the AI hit, you need to call the Emerald AI Damage function:

# Damaging an AI
If you’d like to apply damage to an AI directly, for something like a custom character controller, you can do so with the code below. It is assumed you have a reference to the hit target when doing so.

### Damage
Damages an AI with a customizable damage amount, Target Type, Transform to assign as target, and the amount of ragdoll force applied on death.
```c#
Damage (int DamageAmount, TargetType AttackersTargetType, Transform YourTargetsTransform, int RagdollForce)
```

Example:
```c#
//Damages an AI to the YourTargetReference object
if (YourTargetReference.GetComponent<EmeraldAI.EmeraldAISystem>() != null)
{
   YourTargetReference.GetComponent<EmeraldAI.EmeraldAISystem>().Damage(YourDamageAmount, EmeraldAI.EmeraldAISystem.TargetType.Player, YourPlayerTransform, 400);
}
```

## Damaging the Player
All player damage goes through a helper script called EmeraldAIPlayerDamage. Within the script, there is a function called SendPlayerDamage that receives incoming damage from Emerald AI agents (this script is automatically added to your player). You just need to create your own function within this script that damages the character controller player's health (similarly like what is done with the commented out code that damages other character controllers within this script) then call it within the SendPlayerDamage function.