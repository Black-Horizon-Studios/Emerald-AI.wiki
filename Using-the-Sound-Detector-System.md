# Using the Sound Detection System

**(Emerald AI's Sound Detector System is an upcoming feature that will be available with the v3.2 update. Some names or information may change slightly prior to this update being live)**

Emerald AI's Sound Detector is an external component that gives AI the ability to hear unseen targets by tracking their noise levels. When targets enter an AI's Detection Radius, their movement and velocity are tracked to simulate noise levels. As a target is moving, their sound level is stored and incrementally raises any nearby AI's Threat Amount and when all targets are slow enough, it will lower any nearby AI's Threat Amount. Depending on the Threat Amount an AI reaches, it will trigger a list of modular user set reactions.

![](https://i.imgur.com/7pkgbov.gif)

# Table of Contents
* [Sound Detector System]
   * [Sound Detection Info]
   * [Sound Detection Settings]
   * [Threat Levels]
* [Reaction Objects]
   * [Very Simple Example]
   * [Simple Example]
   * [Intermediate Example]
   * [Advanced Example]
   * [Complex Example]
* [Adding the Sound Detector System to an AI]
   * [Step 1 - Adding the Emerald AI Sound Detector component]
   * [Step 2 - Assigning Reaction Objects]
   * [Step 3 - Adjusting the Sound Detector Settings]
* [Using an Attract Modifier]
   * [Step 1 - Adding an Attract Modifier to a Gameobject]
   * [Step 2 - Specifying the Emerald AI Layers]
   * [Step 3 - Assigning an Reaction Object]
   * [Step 4 - Adjusting the Attract Modifier Settings]

[Sound Detector System]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#sound-detector-system
[Sound Detection Info]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detection-System#sound-Detection-info
[Sound Detection Settings]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#sound-Detection-settings
[Threat Levels]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#threat-levels
[Reaction Objects]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#reaction-objects
[Very Simple Example]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#very-simple
[Simple Example]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#simple
[Intermediate Example]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#intermediate
[Advanced Example]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#advanced
[Complex Example]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#complex
[Adding the Sound Detector System to an AI]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#adding-the-sound-detector-system-to-an-ai
[Step 1 - Adding the Emerald AI Sound Detector component]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#step-1---adding-the-emerald-ai-sound-detector-component
[Step 2 - Assigning Reaction Objects]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#step-2---assigning-reaction-objects
[Step 3 - Adjusting the Sound Detector Settings]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#step-3---adjusting-the-sound-detector-settings
[Using an Attract Modifier]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#using-an-attract-modifier
[Step 1 - Adding an Attract Modifier to a Gameobject]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#step-1---adding-an-attract-modifier-to-a-gameobject
[Step 2 - Specifying the Emerald AI Layers]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#step-2---specifying-the-emerald-ai-layers
[Step 3 - Assigning an Reaction Object]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#step-3---assigning-an-reaction-object
[Step 4 - Adjusting the Attract Modifier Settings]: https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#step-4---adjusting-the-attract-modifier-settings

# Sound Detector System
The Sound Detector System is what allows AI the ability to hear sounds and detect noises made by Attract Modifiers. AI need to have a Emerald AI Sound Detector component applied to it in order to use the sound detector features. This section explains the editors and functionalities of this component. For a detailed guide on adding a Emerald AI Sound Detector component to your AI, please see the section [Adding the Sound Detector System to an AI](https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detector-System#adding-the-sound-detector-system-to-an-ai).

The sound detector system and its settings are split into 2 sections (Sound Detection Info and Sound Detection Settings) with each of the 3 Threat Levels (Unaware, Suspicious, and Aware) having their own settings.

### Sound Detection Info
The Sound Detection Info gives real-time information on the AI's current threat level and its currently detected noise levels.

![](https://i.imgur.com/IKn1Sxg.png)

### Sound Detection Settings
The Sound Detection Settings gives users control over how often sound detection calculations are made, the minimum needed velocity, the how quickly noise level will raise, and how quickly the noise level will fall. There's also an option to control how often an AI can detect [Attract Modifiers](https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Using-the-Sound-Detection-System#using-an-attract-modifier).

![](https://i.imgur.com/iPCEZio.png)

### Threat Levels
There are 3 threat levels with each being triggered when the Current Noise Level value threshold is met. When a target is within an AI's Detection Radius, it will automatically be added to the AI's Sound Detection System so its noise level can be tracked. Multiple targets can be tracked at once and each target's noise data is stored. All targets will contribute to the AI's Noise Detection Level. When an AI's Threat Level thresholds is met, it will invoke the reaction for that Threat Level.

| Threat Level  | Description |
| ------------- | ------------- |
| Unaware  | This will only be triggered after an AI has become suspicious or aware or if its target has been lost or too quite to be detected.  |
| Suspicious  | This will only be triggered once and after an AI has reached a Suspicious Level. It will not trigger again until after the AI has engaged with a target or if it has reached the Suspicious Level.  |
| Aware  | This will only be triggered once and after an AI has reached a Threat Level of Aware. It will not trigger again until after the AI has engaged with a target or if it has reached the Aware Level.  |

![](https://i.imgur.com/OTgg6Jr.png)

# Reaction Objects
Reaction Objects are a list of modular reaction an AI will make when certain sound related mechanics happen, such as hearing a collision noise or reaching the Suspicious Threat Level. These reaction are always followed from top to bottom with various settings for controlling delays and conditions allowing for further unique and believable functionality. Since this is a pretty in-depth and complex system, it will be explained in segments from very simple reaction to more complex ones. Assume the following Reaction Object is called when an AI reaches the Suspicious Threat Level.

### Very Simple
Display a debug message that reads "What was that?!" to the Unity Console.

![](https://i.imgur.com/NSvlGkg.png)

### Simple
Display a debug message that reads "What was that?!" to the Unity Console, move to the loudest detected target, and then wait 3 seconds.

![](https://i.imgur.com/tWSXD9o.png)

### Intermediate
Display a debug message that reads "What was that?!" to the Unity Console, play an emote animation with an ID of 1, delay the next reaction by 1 second, move to the loudest detected target, and then wait 3 seconds.

![](https://i.imgur.com/NPuXmJY.png)

### Advanced
Display a debug message that reads "What was that?!" to the Unity Console, play an emote animation with an ID of 1, delay the next reaction by 1 second, generate 2 waypoints within a radius of 5 units of loudest detected target waiting 2 seconds in between each waypoint, wait for the AI to finish reaching all waypoints, and then display a debug message that reads "Hmm...guess I'm hearing things..." to the Unity Console.

![](https://i.imgur.com/WcOR5b4.png)

### Complex
Display a debug message that reads "What was that?!" to the Unity Console, have the AI enter its combat state (allowing it to equip its weapon and use its combat animations), delay the next reaction by 1 second, set it to use its run animations, generate 2 waypoints within a radius of 5 units of loudest detected target waiting 2 seconds in between each waypoint, wait for the AI to finish reaching all waypoints, exit its combat state (allowing it to unequip its weapon and use its non-combat animations), reset all other settings back to their defaults, and then display a debug message that reads "Hmm...guess I'm hearing things..." to the Unity Console.

![](https://i.imgur.com/lfYFfV6.png)

# Adding the Sound Detection System to an AI
Ensure your AI is fully setup through the Emerald AI Setup Manager and that it is fully working with all needed animations and settings. If you have not done this yet, please see the [Setting up an AI](https://github.com/Black-Horizon-Studios/Emerald-AI/wiki/Creating-a-New-AI) section.

## Step 1 - Adding the Emerald AI Sound Detection component
Attach an EmeraldAISoundDetection script to your AI by going to the bottom of your AI and pressing the Add Component button.

![](https://i.imgur.com/CxP9pBU.png)

To make things easier to edit, you can minimize the component by clicking it and then dragging the it as the top component on your AI.

![](https://i.imgur.com/yFOTSF3.png)

![](https://i.imgur.com/zrTsRcV.png)

Select the Emerald AI Sound Detection component so that it is visible like below.

![](https://i.imgur.com/dmwbhsh.png)

## Step 2 - Assigning Reaction Objects
After adding a new Emerald AI Sound Detection component, each of the reaction slots will be blank. These reaction slots control what reactions the AI takes when each Threat Level is met. An Reaction Object holds a list of reactions that the AI will follow in order.

![](https://i.imgur.com/71mFLpS.png)

Assign an Reaction Object to each slot. While starting off and familiarizing yourself with the Sound Detection System, it is recommend to use the included example Reaction Objects. Assign the Unaware reaction object, to the Unaware reaction slot, the Suspicious reaction object, to the Suspicious reaction slot, and the Aware reaction object, to the Aware reaction slot.

![](https://i.imgur.com/ao8yzFl.png)

## Step 3 - Adjusting the Sound Detection Settings
After the AI has an Emerald AI Sound Detection component and Reaction Objects assigned for each Threat Level, it has sound detection capabilities. Users can fine tune the Sound Detection Settings to suit their needs. 

Note: The higher the Check Increment, the more accurate the sound detection process will be. The Min Velocity Threshold controls the minimum velocity will be needed to increase an AI's Threat Level and Current Detected Noise Level (CDNL). When this happens, the AI's CDNL will be increased by the Attention Rate. If all detect targets' velocity is below the Min Velocity Threshold, it will decrease the CDNL by the Attention Falloff.

![](https://i.imgur.com/iPCEZio.png)

An AI's levels update in real-time which can be seen in the Sound Detection Info within the editor. This can further help users finetune their Sound Detection Settings.

![](https://i.imgur.com/IKn1Sxg.png)

# Using an Attract Modifier
The Attract Modifier will attract AI that are within range and invoke the 'Attract Reaction'. The object the Attract Modifier is attached to will be the source of attraction. This system is intended to extend the functionality of the Sound Detection component by allowing certain objects, collisions, and custom calls to attract nearby AI.

![](https://i.imgur.com/PwqO0ZJ.png)

## Step 1 - Adding an Attract Modifier to a Gameobject
Attach an AttractModifier script to your AI by going to the bottom of your AI, pressing the Add Component button, searching for the AttractModifier script, and selecting it.

![](https://i.imgur.com/7M8zXd3.png)

## Step 2 - Specifying the Emerald AI Layers
After you have added an AttractModifier to your object, you will need to specify your Emerald AI Layer. When the AttractModifier is triggered, it will send information to all detected AI with this layer that are in range.

![](https://i.imgur.com/BDqYaz0.png)

## Step 3 - Assigning an Reaction Object
Next, you will need to assign an Reaction Object 

## Step 4 - Adjusting the Attract Modifier Settings