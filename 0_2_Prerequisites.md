## Prerequisites

[**Asset Studio GUI**](https://github.com/Perfare/AssetStudio)   
use to rip and decompile assets from the unity game. specifically cracking open Assetbundles.

[**Blender**](https://www.blender.org/download/) (perferably version 5.x or above)   
use to model and rig your skins.

[**Unity 2021.3.33f1**](https://docs.unity.com/en-us/hub)   
use to Compile your skin as a mod for the game.

## Understanding the basic process

<div style="background-color:black;">anything ive mentioned here is on the basis of it working straight out of the box. Unity is a very very flexible engine, technically anything can be done if you know what to do.</div>

Risk of rain 2 skin creation works by replicating the vanilla function of adding skins, adding **Skin Definition (SkinDef)** to the available skins to the survivor.

a Survivor is loaded with a predetermined Immutable assortments of object (Armature, set of Renderers, Particle System etc.). Some of those can be manipulated through using SkinDef. this is how you can change the model and texture of a skin.

one of the common Renderer is SkinnedMeshRenderer. this is linked to an Armature (its the bones thing that manipulates the mesh to move a certain way). The Mesh on SkinnedMeshRenderer must Match the Armature's Bone and its Order to load properly.

So in the modding process, we need get the original from the RoR2, so we have the armature then swap that model out for our own Model but retain the same armature then plug that back into the game.

