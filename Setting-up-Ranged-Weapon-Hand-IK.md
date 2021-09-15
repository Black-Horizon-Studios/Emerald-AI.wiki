# Setting up Ranged Weapon Hand IK
Emerald AI 3.0 features a built-in hand IK system that allows AI who use the Ranged Weapon Type to accurately place their hands at specified points. 

**Note: Version 3.0 of Emerald AI and a Humanoid Rig Animation Type are required to use this feature.**

## Step 1
First, you will need to add the Hand IK component to your already setup AI agent. If you have not already setup your AI please see the ___ section. To add a Hand IK component, select the desired AI, press the Add Component button, and type in EmeraldAIHandIK.

![](https://i.imgur.com/jvVc5ub.png)

You should now see the Emerald AI Hand IK component.

![](https://i.imgur.com/PUvAfce.png)

## Step 2
Next, a Hand IK Profile needs to be created. This profile is what will store the hands' position and rotation values. To do this, press the 'Create Hand IK Profile' button. This will open up a saving panel so users can name and specify the saving location of the create file.

![](https://i.imgur.com/OJREs06.png)

After you have chosen a name, saving location, and pressed the Save button, the EmeraldAIHandIK editor will be updated to look like the following.

![](https://i.imgur.com/54AU9v4.png)

## Step 3
In order to edited the Hand IK Points, you must be in runtime as the changes need to be seen in real-time while IK is active. Starting the scene will update the EmeraldAIHandIK editor.

![](https://i.imgur.com/dwd8M6h.png)

Pressing either the 