# Using the Sound Detection System

<span style="color:red"> *(Emerald AI's Sound Detection system is an upcoming feature that will be available with the v3.2 update)*</span>

<span style="color:blue">some *blue* text</span>

Emerald AI's Sound Detection system is an external component that gives AI the ability to hear unseen targets by tracking their noise levels. When targets are heard, their movement and velocity is tracked to simulate noise levels for nearby AI to detect. As a target is moving, their sound level is stored and incrementally raises any nearby AI's Threat Level. Depending on the Threat Level an AI reaches, it will trigger a list of modular user set actions (such as move to the loudest target's position or generate a new waypoint to get a better look at what might be making noises).

The Sound Detection System has two components; the main Sound Detection script that is responsible for calculating noises and detecting noisy targets and a modifier script called Attract Modifier that extends the sound detection system for even more functionality. This section will be broken down into two sections, one for each script. It's best to start with the Sound Detection System section first as this is required to use an Attract Modifier.

# Sound Detection System
To use the Sound Detection System, ensure your AI is fully setup through the Emerald AI Setup Manager and that it is fully working with all needed animations and settings.

## Step 1
Attach an EmeraldAISoundDetection script to your AI by going to the bottom of your AI and pressing the Add Component button.

![](https://i.imgur.com/CxP9pBU.png)

To make things easier to edit, you can drag the newly added component as the top component on your AI.

![](https://i.imgur.com/yFOTSF3.png)

![](https://i.imgur.com/zrTsRcV.png)

## Step 2
Now that the Sound Detection System has been added, it should look like the following:

![](https://i.imgur.com/LQE1uOM.png)

The Sound Detection Component is broken down into 3 threat levels with each being triggered when the Current Noise Level value threshold is met:

Unaware - Controls the actions that happen when the AI becomes unaware. This will only be triggered after an AI has become suspicious or aware or if its target has been lost or too quite to be detected.

Suspicious - Controls the actions that happen when an AI reaches a Suspicious Level. This will only be triggered once and after an AI has reached a Suspicious Level. It will not trigger again until after the AI has engaged with a target or if it has reached the Unaware Level.

Aware - Controls the actions that happen when an AI reaches a Aware Level. This will only be triggered once and after an AI has reached a Threat Level of Aware. It will not trigger again until after the AI has engaged with a target or if it has reached the Unaware Level.
