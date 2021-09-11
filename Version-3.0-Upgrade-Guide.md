# Version 3.0 Upgrade Guide
Before upgrading to version 3.0, it is recommended that users backup their projects. You can see all the changes made here: [Version 3.0 Release Notes](https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Version-Release-Notes#30)

## Upgrading the Animator Controller
First, you will need to go to the Animation tab. At the bottom, underneath Animation Profile, a new button has been added to assist in updating process. The Regenerate Animator Controller button allows user to update the selected AI's Animator Controller to the most current version. Pressing this button is all users have to do to update their Animator Controller to version 3.0.

![](https://i.imgur.com/7qyM5XW.png)

## Variable Name Changes
Several variables have also been renamed which means the settings' value have been reverted to the default. If you used these settings, you will need to reapply them.

### EmeraldAIAbility
* ArrowProjectile within the EmeraldAIAbility script has been changed to SticksIntoObject.
* UseCastSound within the EmeraldAIAbility script has been changed to UseCreateSound.
* CastSound within the EmeraldAIAbility script has been changed to CreateSoundsList. 
* UseCastEffect within the EmeraldAIAbility script has been changed to UseCreateEffect.
* CastEffect within the EmeraldAIAbility script has been changed to CreateEffect.

### EmeraldAISystem
* UseBloodEffect within the EmeraldAISystem script has been changed to UseHitEffects.
* UseRunAttack within the EmeraldAISystem script has been changed to UseRunAttacks.