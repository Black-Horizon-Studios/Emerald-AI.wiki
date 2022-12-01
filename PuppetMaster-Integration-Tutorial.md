This tutorial will help users get Emerald AI working with PuppetMaster. This allows AI to be knocked with down ragdoll physics and get back up. 

**Note: Emerald AI 3.2.1 or above is required for this tutorial.**

## Step 1
First, users will need to import the included PuppetMaster Support UnityPackage file. This will add additional items to PuppetMaster Support folder. It is recommended that users test out the included PuppetMaster Example scene to see how things work and are setup.

## Step 2
Select the desired AI and set it up as PuppetMaster recommends. This will add additional PuppetMaster components and place your Emerald AI agent within a Puppet parent. 

##Step 3
Find the gameobject containing your Emerald AI Editor and apply a Location Based Damage component to it. Once done, press the Get Colliders button on the Location Based Damage component. This will get all the ragdoll components that were created during the PuppetMaster setup from the step above.

## Step 4
Find the PMEmeraldAIExtension script and assign it to the gameobject containing your Emerald AI Editor. This stops certain functionality when the AI is unbalanced or killed.

## Step 5
PuppetMaster requires certain Animation States be added to an AI's Animator Controller. All you have to do is find the Humanoid Puppet (included with PuppetMaster) and 

## Step 6
The AI should now be working with PuppetMaster. Test the AI out to ensure everything is working correctly. The AI should be able to be knocked down with ragdoll physics and get back up.