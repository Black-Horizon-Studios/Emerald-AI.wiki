# Emerald AI Version Release Notes
Here you can see all of Emerald AI's Release Notes starting from version 2.4.1.


## 2.4.1
Hey everyone!

Emerald AI 2.4.1 has been submitted and is awaiting approval. I call this update the Quality of Life Update. It addresses all of the bugs users have been having, adds tons of new features to decrease the amount of time it takes to create an AI, and adds some much needed API. This update also replaces AI Name, Title, and Level UI with Unity's UI system instead of using the Text Mesh system which allows for more features and cleaner looking text (There shouldn't be anything users have to do on their end). All of the new features, improvements, and bug fixes are detailed below.

This is just one update of many updates to help Emerald AI be the most solid and dependable AI system out there. If you have any requests for future updates or improvements, feel free to let me know.

Features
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

* Bug Fixes
* Fixed an issue where Emerald AI would through incorrect "Missing Death Animation" warning message.
* Fixed an issue with the First Detected option when using the Line of Sight Detection Type that would not properly detect the target.
* Fixed an issue that resulted in the AI getting stuck at a speed of 0.05 when generating a destination to enclosed areas such as a room.
* Fixed an issue that would allow an AI using non-Root Motion animations to sometimes briefly move while playing stationary attack animations.
* Fixed an issue that stopped a Cautious non-Coward AI from being reverting to its original behavior after turning aggressive.
* Fixed an issue that would make an AI skip the next ordered attack animation when using the Order Pick Type while using a min and max Attack Speed of 0.
* Fixed an issue that would sometimes cause AI using Root Motion to stutter when arriving to their destinations.
* Fixed some scripts that had inconsistent line endings messages.
* Fixed a bug that caused run attacks to generate damage from stationary attacks.
* Fixed an issue that would make make run attacks aim towards an incorrect destination.
* Smoothed out transition of AI using Root Motion when transitioning between idling and moving animations.
* Updated Ability Object editor so it properly serializes to allow undo and redo to work. This also allows changes to mark the scene as dirty, which could have lead to changes not being saved to Ability Objects.
* Made the new default Behavior Type Aggressive when setting up a new AI since most users use this setting. This will help make things easier for newer users in case it's missed.
* When Debugging Tools are enabled, all options are enabled by default (To Clarify, this does not affect AI who do not have Debugging Tools enabled).
* Added full support of obstruction detection to melee attacks. This mostly worked prior to the this version, however, some users would run into issues with open and closeable doors.
* Reduced capped Attack Distance from 1.5 to 0.5 within the Emerald AI Editor as some users were needing this value to be lower.
* Improved use of turning animations when wandering.
* Improved the Combat Text System's Animation Types' movements so they work with a wider range of camera angles/types.

* New API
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