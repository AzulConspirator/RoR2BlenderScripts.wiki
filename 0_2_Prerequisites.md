## Prerequisites

[**Asset Studio GUI**](https://github.com/Perfare/AssetStudio)   
use to rip and decompile assets from the unity game. specifically cracking open Assetbundles.

[**Blender**](https://www.blender.org/download/) (perferably version 5.x or above)   
use to model and rig your skins.

[**Unity 2021.3.33f1**](https://docs.unity.com/en-us/hub)   
use to Compile your skin as a mod for the game.

## Understanding The Process

> [!note] 
> ###### anything mentioned here is on the basis of it working straight out of the box. Unity is a very very flexible engine, technically anything can be done if you know what to do.

Risk of rain 2 skin creation works by replicating the vanilla skins,utilizing **Skin Definition (SkinDef)** to determine what is shown on the survivor.

Survivors is loaded with a predetermined Immutable assortments of object (Armature, set of Renderers, Particle System etc.). Using **SkinDef**, it tells the Renderers what to show on the Survivor, determining what materials and models to load in.

one of the common Renderer is SkinnedMeshRenderer. this is linked to an Armature (its the bones thing that manipulates the mesh to move a certain way). The Mesh on SkinnedMeshRenderer must Match the Armature's Bone and its Order to load at all.

So in the modding process, we need get the original Armature from the RoR2, so our own Model has the right bone data back into the game.

