# Emerald AI Version Release Notes
Here you can see all of Emerald AI's Release Notes starting from version 2.4.0.

## Table of Contents
* [2.4.2.1](https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Version-Release-Notes#2421)
* [2.4.2](https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Version-Release-Notes#242)
* [2.4.1.1](https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Version-Release-Notes#2411)
* [2.4.1](https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Version-Release-Notes#241)
* [2.4.0](https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Version-Release-Notes#240)

## 2.4.2.1
Improvements
• Added Dynamic Waypoint Wander Layers LayerMask to the Emerald AI Editor (Located under Temperament>Wander Type Settings) to choose which layers will be detected when generating dynamic waypoints. By default, this is set to Everything.
• Added an error message that's displayed in the Unity Console if an AI has a Faction Relation of Enemy that is also their current Faction as this leads to incorrect target detection.
• Added ChangeFaction to Emerald AI's API that can change an AI's faction, given that it exists in the Faction Manager.
• Added CheckForPlayerDetection to Emerald AI's API that checks if the player is currently detected within the AI's detection radius.
• Added DebugLogMessage to Emerald AI's API that allows users to pass a message that's visible within the Unity Console.
• Added GetDistanceFromTarget to Emerald AI's API that gets the distance between the AI and its current target.
• Reworked the OnAttack event to be OnAttackStart event. This fires an event when the AI's attack animation starts playing. This event often lead to confusion. This rework, along with the addition of OnAttackEnd, should increase functionality and make the two events more clear with what they do. 
• Added OnAttackEnd event. This fires an event when the AI's attack animation ends playing. Note: This event only works for Melee weapon types.
	
Bug Fixes
• Stopped dynamic waypoints from detecting IsTrigger colliders as they often interfered with generating waypoints reliably. 
• Fixed an error that would sometimes happen when using the LocationBasedDamage component.
• Fixed a bug that didn't allow an AI to take damage if it was the child of another object.
• Fixed an issue that would sometimes happen if there was a rigidbody attached to an AI and the AI was using LocationBasedDamage.
• Fixed a bug that would sometimes allow an AI's projectiles to collide with its own colliders, when using the LocationBasedDamage component.
• Fixed a bug that stopped brave AI to not reset their behavior back to brave when returning to their starting position.
• Updated the description of the Obstruction Ignore Layers setting.
• Updated the description of the OnStartCombat event.

## 2.4.2
• Added Location Based Damage which allows colliders within an AI to receive damage and have customizable damage multipliers, such as headshot doing more damage than hits to limbs. This is explained more in-depth here: <a href="https://forum.unity.com/threads/released-emerald-ai-2-4-1-the-ultimate-universal-aaa-quality-ai-solution.336521/page-110#post-6898877">Emerald AI Location Based Damage</a>
• Improved how the obstruction code works by ignoring all internal colliders. If the detected collider is a child of the target, it is no longer considered obstructed. This issue has lead to a lot of confusion, especially with character controllers that have hidden colliders. 
• Fixed a bug that didn't allow the Starting Distance Type to work correctly
• Fixed a bug that didn’t allow an AI to return to their starting position correctly.

## 2.4.1.1
• Fixed an issue with the Emerald AI editor not being displayed correctly with computers that use Linux
• Improved the way Emerald AI's Editor width is calculated so they editor scales more evenly and looks better (this goes for all operating systems).
• Upgraded the minimum version Emerald AI uses to Unity 2018.3 as Unity automatically upgrading the project sometimes caused issues. 
• Moved all Terrain Layers to proper folders so _TerrainAutoUpgrade isn't present upon importing.
• Renamed all Terrain Layers.
• Added Animator Culling Mode to the Emerald AI editor to control an AI's Animator's culling mode from within the Emerald AI editor. By default, this setting is set to Always Animate as Cull Update Transforms typically causes an issue with AI who die off-screen making them freeze in T-pose, when using animation deaths.
• Added SetPlayerRelation to Emerald AI's API to change an AI's relation with the player during runtime.
• Added ChangeOffsensiveAbilityObject to Emerald AI's API to change the ability object of the specified index within an AI's Offensive Abilities List.
• Added ChangeSupportAbilityObject to Emerald AI's API to change the ability object of the specified index within an AI's Support Abilities List.
• Added ChangeSummoningAbilityObject to Emerald AI's API to change the ability object of the specified index within an AI's Summoning Abilities List.
• Added GetDistanceFromTarget to Emerald AI's API that returns the current distance between the AI and their current target.
Added ReturnToDefaultState to Emerald AI's API that sets an AI back to its wandering Default State.
• Fixed an issue with the Emerald AI editor not being displayed correctly with computers that use Linux.
• Fixed a bug with Companion and Aggressive AI that would sometimes freeze if they were in combat and their target was destroyed or null.
• Fixed a bug that would cause an AI to sometimes freeze in T-pose. The typical cause of this issue was when an AI's Animator was set to Cull Update Transforms and an AI would die off-screen.
• Fixed a bug with the UpdateAIMeleeDamage function within the EmeraldAIEventsManager script.
• Fixed a bug with the ReachedDestinationEvent that made it sometimes not trigger reliably.
• Fixed a bug with an AI's projectiles that wouldn't set the projectiles collider radius properly with the first shot.
• Fixed a bug that didn't allow AI who returned to their starting position, after exceeding the user set distance, to return correctly.
• Fixed an issue that happened with the Playable Demo scene when updating from certain versions of Unity.

## 2.4.1

**Features**
* Redid the AI's Name UI using Unity's UI system instead of the TextMesh system. This allows for further control and more customization.
* Redid the AI's Level UI using Unity's UI system instead of the TextMesh system. This allows for further control and more customization.
* Emerald AI's built-in UI system now supports Rich Text so users can utilize Unity's Markup Format system such as <size=6><color=yellow>AI's Title</color></size> or <b>AI's Name</b> right from within the Emerald AI Editor. This also allows an AI title to be a different color than their name.
* A button has been added to the Emerald AI Editor to copy an AI's non-combat movement animations to their combat movement animations, given that they use the same animations, to avoid having to manually reapply the same animations.
* A button has been added to the Emerald AI Editor to check for any needed missing animations, while in the Unity Editor, and debug all missing animations to the Unity Console.
* A button has been added to the Emerald AI Editor to take users to a tutorial for creating and using Attack Sounds. Since they are done through Animation Events, this often lead to confusion on how they were created. Clarification has also been added that Attack Sounds use Animation Events and do not automatically play.
* A button has been added to the Emerald AI Editor to take users to a tutorial for creating and using Death Sounds (When using death animations). Since they are done through Animation Events, this often lead to confusion on how they were created. Clarification has also been added that Death Sounds (When using death animation) use Animation Events and do not automatically play.
* A button has been added to the Emerald AI Editor to take users to a tutorial for creating and using Warning Sounds (When using the proper Behavior and Confidence Types). Since they are done through Animation Events, this often lead to confusion on how they were created. Clarification has also been added that Warning Sounds (When using the proper Behavior and Confidence Types) use Animation Events and do not automatically play.
* Added an Attack Impact Effect to the Melee Attacks List so users no longer have to add one via OnAttackEvents. This allows each melee attack to have its own impact effect that plays at its target's location. If no effect is applied, this feature will be ignored. This feature is different to that of the effects within Hit Effect section.
* Added an option within the UI tab to control the position of the AI's Level UI.
* Added an option within the UI tab to control whether or not an AI's Name will use an outline effect.
* Added an option within the UI tab to control whether or not an AI's Level will use an outline effect.
* Added an option within the UI tab to control the Name UI's Outline Size.
* Added an option within the UI tab to control the Name UI's Outline Color.
* Added an option within the UI tab to control the Name UI's Font.
* Added an option within the UI tab to control the Level UI's Outline Size.
* Added an option within the UI tab to control the Level UI's Outline Color.
* Added an option within the UI tab to control the Level UI's Font.
* Added an option within the UI tab to control the line spacing between an AI's Name and Title.
* Added an option within the UI tab to control the max size the UI will be scaled when a player is getting further away from an AI's UI.
* Added an option to the Combat Text Manager that controls the target types that will be affected by the Combat Text System. This includes options to have the combat text only be displayed on AI (including non-AI targets), only on Players, or be displayed on both AI and players (the default setting).
* Added an option to control the overall height of the text for the Combat Text System within the Combat Text Manager.
* Increased the Combat Text Manager's Font Size cap to 50, up from 30.
* Added full support of obstruction detection to the Debug Tools for melee attacks.
* Added an AI's current target's Target Type to be displayed when using the Debug Log Targets option when using the Debug Log Tools.
* Added an option within the Debugging Tools for projectiles to Debug Log the object they collided with to the Unity Console. This should help users who are unsure as to why an AI's projectile is not hitting their target. This is often a  hidden collider on the player. Using this option will make this easier to identify.
* Added a button to the Detection Options to automatically find an AI's head transform so users don't have to manually search through their AI for it. The effectiveness of this is largely dependent on how well the developer of the model named a model's transforms.
* Added an option to adjust the overall text height to the Combat Text Manager.
* Added an OnHealEvent to Emerald AI's Event tab that is called when an AI cast a healing ability.
* Added an OnCtricalHitEvent to Emerald AI's Event than that is called when an AI successfully lands a critical hit.
* Added Critical Hits Sound List to the Sounds tab. Critical hit sounds will play when an AI successfully lands a critical hit when using the Melee Weapon Type. This feature can be disabled by simply leaving the Critical Hits Sounds List empty.

**Bug Fixes**
* Fixed an issue where Emerald AI would through incorrect "Missing Death Animation" warning message.
* Fixed an issue with the First Detected option when using the Line of Sight Detection Type that would not properly detect the target.
* Fixed an issue that resulted in the AI getting stuck at a speed of 0.05 when generating a destination to enclosed areas such as a room.
* Fixed an issue that would allow an AI using non-Root Motion animations to sometimes briefly move while playing stationary attack animations.
* Fixed an issue that stopped a Cautious non-Coward AI from being reverting to its original behavior after turning aggressive.
* Fixed an issue that would make an AI skip the next ordered attack animation when using the Order Pick Type while using a min and max Attack Speed of 0.
* Fixed an issue that would sometimes cause AI using Root Motion to stutter when arriving to their destinations.
* Fixed some scripts that had inconsistent line endings messages.
* Fixed a bug that caused run attacks to generate damage from stationary attacks.
* Fixed an issue that would make make run attacks aim towards an incorrect destination, when using Root Motion.
* Smoothed out transition of AI using Root Motion when transitioning between idling and moving animations.
* Updated Ability Object editor so it properly serializes to allow undo and redo to work. This also allows changes to mark the scene as dirty, which could have lead to changes not being saved to Ability Objects.
* Made the new default Behavior Type Aggressive when setting up a new AI since most users use this setting. This will help make things easier for newer users in case it's missed.
* When Debugging Tools are enabled, all options are enabled by default (To Clarify, this does not affect AI who do not have Debugging Tools enabled).
* Added full support of obstruction detection to melee attacks. This mostly worked prior to the this version, however, some users would run into issues with open and closeable doors.
* Reduced capped Attack Distance from 1.5 to 0.5 within the Emerald AI Editor as some users were needing this value to be lower.
* Improved use of turning animations when wandering.
* Improved the Combat Text System's Animation Types' movements so they work with a wider range of camera angles/types.
* Added a warning message to the Emerald AI Editor to create a Melee Run Attack if it's enabled and the Melee Run Attack List is empty.
* Base Combat Text height is now based off of an AI's Hit Transform.

**New API**
* Added UpdateHealth(int MaxHealth, int CurrentHealth) to EmeraldAIEventsManager to update the AI's Max Health, Current Health, and health bar, if it's enabled
* Added SearchForClosestTarget() to EmeraldAIEventsManager to search for a new target that's closest to the AI within an its detection radius.
* Added SearchForRandomTarget() to EmeraldAIEventsManager to search for a new random target that's within an AI's detection radius.
* Added FleeFromTarget(Transform FleeTarget) to EmeraldAIEventsManager to allow an AI to flee from the specified target.
* Added UpdateAIMeleeDamage(int MeleeAttackNumber, int MinDamage, int MaxDamage) to EmeraldAIEventsManager to update an AI's melee attack damage.
* Added UpdateAIAttackSpeed (int MinAttackSpeed, int MaxAttackSpeed) to EmeraldAIEventsManager to update an AI's attack speed.
* (A much needed feature) Added RotateAITowardsTarget(Transform Target, int Duration) to EmeraldAIEventsManager to allow AI to stop what they are doing and rotate to the specified Target parameter for the length of the Duration parameter. If a Duration of -1 is used, the length will be indefinite and can be canceled with CancelRotateAITowardsTarget().
* Added RotateAITowardsPosition(Vector3 TargetPosition, int Duration) to EmeraldAIEventsManager. An alternative to RotateAITowardsTarget if for some reason a Transform can't be used. If a Duration of -1 is used, the length will be indefinite and can be canceled with CancelRotateAITowardsPosition().
* Added CancelRotateAITowardsTarget() to EmeraldAIEventsManager to cancel RotateAITowardsTarget as explained above.
* Added CancelRotateAITowardsPosition() to EmeraldAIEventsManager to cancel RotateAITowardsPosition as explained above.
* Added RotateAIAwayFromTarget(Transform Target, int Duration) to EmeraldAIEventsManager to allow AI to stop what they are doing and rotate away from the specified Target parameter for the length of the Duration parameter. If a Duration of -1 is used, the length will be indefinite and can be canceled with CancelRotateAIAwayFromTarget().
* Added RotateAIAwayFromPosition(Vector3 TargetPosition, int Duration) to EmeraldAIEventsManager. An alternative to RotateAIAwayFromTarget if for some reason a Transform can't be used. If a Duration of -1 is used, the length will be indefinite and can be canceled with CancelRotateAIAwayFromPosition().
* Added CancelRotateAIAwayFromTarget() to EmeraldAIEventsManager to cancel RotateAIAwayFromTarget as explained above.
* Added CancelRotateAIAwayFromPosition() to EmeraldAIEventsManager to cancel RotateAIAwayFromPosition as explained above.


## 2.4.0.1
Additions
• Added GetAIRelation(EmeraldAISystem EmeraldTarget) to the EmeraldAIEventsManager to get an AI's current relation to the EmeraldTarget relation.
• Added GetPlayerRelation() to the EmeraldAIEventsManager to get an AI's current relation to the player.

Fixes
• Fixed an issue with the Run Attack Animation Event warning that would be displayed, even if the proper event was created.
• Fixed an issue with the Faction Data not syncing or updating newly added factions properly.


## 2.4.0

**Features**
* The Completely redesigned faction system has been improved to support as many faction relations as needed so users are no longer capped at 5. This new method also allows factions to be added, removed, and modified during runtime. New faction API has been added to the EmeraldAIEventsManager.
* Redesigned the player relation system to 3 categories like the faction system; Enemy (An AI will react to the player according to their Behavior Type), Neutral (An AI will need to be hit by the player to react to their Behavior Type), and Friendly (An AI will not react to the player, even if they are damaged by them)
* Added OnKillTargetEvent Emerald AI Unity Event to the Emerald AI Editor. 
* Added OnDoDamageEvent Emerald AI Unity Event to the Emerald AI Editor. 
* Put the faction options in its own tab called Faction Options to keep the Detection Options section less cluttered.
* Added a Random option to the Target Picking setting. This allows an AI to pick a random  targets from all available targets within an AI's detection radius upon entering combat. This helps the AI target picking to feel more dynamic and less precise so the same, most logical target, isn’t always picked.
* Included a few more example systems such as damage AI by collision, another damage AI example system limiting the damage to customizable angle, a test event script that can be used to debug logs Emerald AI Unity Events.
* New documentation - All Emerald AI documentation has been moved to the Official Emerald AI Wiki site. This site is better formatted so much more information can be covered. 

**Additional Animations**
Animations have been increased to the following. This brings the total up to about 100 usable animations. Note: This requires all Animator Controllers to be regenerated to utilize new animations.
* 6 Melee Hit Animations, up from 3
* 6 Melee Attack Animations, up from 3
* 6 Melee Death Animations, up from 3
* 6 Ranged Hit Animations, up from 3
* 6 Ranged Attack Animations, up from 3
* 6 Ranged Death Animations, up from 3
* 6 Hit (non-combat) Animations, up from 3
* 6 Idle Animations, up from 3
* 10 Emote Animations, up from 3


**Fixes**
* Fixed an issue with the GUILayout.SelectionGrid buttons' height in the Emerald AI editor and Unity 2019.3+
* Fixed block angle calculations to be more accurate.
* Fixed an issue that didn't allow ranged AI to move to their target when having low attack speed (near 0).
* Fixed an issue that allowed a Cautious AI to play its warning animation while attempting to move to its wandering destination.
* Fixed a rare issue that didn't allow the Animator Controller Updater to update some animations accurately.
* Fixed the issue "ArgumentException: UnpackPrefabInstance must be called with a Prefab instance." that happened with newer version of Unity when using the Emerald AI Setup Manager and a non-prefab object.
* Fixed an issue that applied the wrong speed settings to an AI's Backup state when using the Both Weapon Type setting.
* Fixed an issue that allowed an AI to play a blocking sound if they were blocking than transitioning to its turn animations.
* Fixed an issue that allowed an AI to get stuck in the SeachForTarget function for a few seconds when sometimes switching between targets.
* Fixed a few Emerald AI console warning messages that happened even when the proper animations and animation events were applied. 
* Fixed an issue that caused the AI's look at feature to glitch when no targets were left and it was transitioning back to its default look at position.
* Fixed an issue that made AI walk or run slow when using Root Motion movement type (This was related to the Rigidbody Component and some newer versions of Unity)
* Removed the Rigidbody component from the Emerald AI system as it is no longer needed and caused issues with the Animator Controller in some newer versions of Unity.
Improved the AI's look at feature to be smoother and more responsive when switching between targets.