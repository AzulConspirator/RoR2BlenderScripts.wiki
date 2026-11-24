## Step 3 \- Unity

I learned how to do this part from a video by Audrey from Earth that is now outdated, found here: [https\://youtu.be/tQUqlNFgrDM](https://youtu.be/tQUqlNFgrDM) 

### Setup

Time for the *fun* part.  
Open up a new Unity file and go to the Windows tab. Press Package Manager.

![][image27]

Click the \+ at the top left corner and press "Add package from git URL…". Insert [https\://github.com/KingEnderBrine/RoRSkinBuilder.git](https://github.com/KingEnderBrine/RoRSkinBuilder.git) and press "Add". The package manager will take a second to install the necessary features.

![][image28]

Now that it's done installing, close the Package Manager and right click the area instead of the Assets folder. Navigate to Create \> Folder and name it "Resources". Put your FBX, and textures into this folder. You can drag your FBX into the viewport to preview it\!

![][image29]

### Making Materials

Right click the empty space in the Resources folder. Go to Create \> Material.

![][image30]

Under the Shader on the top right corner, click the dropdown and navigate to Fake RoR \> Hopoo Games \> Deferred \> Standard.

![][image31]

There's a *lot* in here, but I'll walk you through what all of this means and ignore what you (probably) won't need for your first skin.

**Main Color**  
This is the colour of the material underneath the texture you're going to use. It's white by default and you usually won't need to touch it, but if you're using really light colours you might want to consider making it grey. You can also use this to tint the overall colour of your skin.

In all instances where X Y Z appears, it is a stand in for RGB.

**Base(RGB) Specular Scale (A)**  
This is the diffuse layer, a.k.a. where your base texture is going to go. Drag your imported texture into the square on the right side to apply it. This works wherever you see a square that says "None (Texture)" on it.

**Normal Map**  
You might have noticed that RoR2 uses weird red normal maps. Ignore those and just use the usual purple ones.

**Emission**  
Fun glowy bits\! The emission texture can be coloured, though I usually use black and white. Black being no light and white being full light. The Emission Colour section uses RGB values, and can change the colour of the light that the character emits. You may need to adjust the Emission Power to give it a bit more oomph or tone it down.

**Speculars**  
This part is a little weird. Risk of Rain 2 stores specular information(shininess) in its alpha/transparency layer. If you were wondering why your ripped textures seemed to literally be missing colours, it's still there, there's just alpha applied to it.  
Opaque textures will appear matte and transparent textures will appear shiny. You can make the game ignore the alpha channel by checking the "Ignore Diffuse Alpha for Speculars" box.  
The Specular Strength and Specular Exponent sliders control the shininess levels of the areas affected by specularity.

**Cull**  
This dropdown controls backface culling, a.k.a if your meshes are double faced. For Bandit, we want this to be Off, but there are some times where you might want to keep it on Back.

**Screenspace Dithering**  
Enable this\!

**Fresnel Emission**  
This is another complex section. Check "Enable Fresnel Emission" to make your character's palette look different in different environments. I won't go over fresnel emissions in this guide, but I recommend looking into it if you want to try and make some cool looking shiny materials.

**Flowmap**  
Another section I won't go over in detail, but it's basically a more complex version of Emission. It's what Artificer's Meridian skin, Mercenary's sword, and Seeker's Mastery skin's glowy bits use. Theoretically you could use it for some *cool* looking effects, but it has limitations. I wouldn't touch this part for a first skin.

Repeat this for all materials you have. Every mesh can only have one material assigned\*

*\* They can have multiple. It won't work the way you think. Refer to Extra section.*

Like the FBX, you can drag your materials onto your model to preview the base colours in Unity. It won't look like this in game, don't worry. It's mostly to check that your UVs aren't messed up.

![][image32]

### Mod Info and Skin Definitions

Make another folder in the Asset Folder and name it whatever you want. It won't matter for the mod, but you'll probably want to name it after your mod. I'm naming mine AngelBandit.

You technically don't need to rename anything in your Unity files, but pays to be organized. You better name your files accordingly in Unity if you don't want to accidentally have name overlaps or forget where things are. 

![][image33]

![][image34]

Click into whatever you named your non-resource folder and right click the empty space. Go to Create \> RoR Skins \> SkinModInfo. Rename the file to something like "\[Name of your mod\]Info".

![][image35]

On the right side of the screen, you're gonna see spaces that you will need to fill in.

![][image36]

Mod Name: The name of your mod.

Author \- Your name\!

Version \- Follows the Major.Minor.Patch format.

Skins \- Increase this to one. We'll come back to this later.

Next, create a new folder and rename it to the name of the skin. Go into it and right click the empty space, go to Create \> RoR Skins \> Skin Definitions. Rename it to "\[Name of your skin\]Def".

![][image37]

We're going to go through this one at a time.

**Body Name**  
The internal name of the character found in the SurvivorRenderIndex file in the RoR2BlenderScripts website. In our case, it's Bandit2Body.

**Name Token Localizations**  
Increase this by one. Open the Element 0 dropdown. Under language, put "en" and then the name of the skin.

![][image38]

**Icon**   
The palette of your character that people will click. Checking "Create From Colors" will let you generate one in Unity. I keep the Unlockable Name the same as the one in Name Token Localizations.

**Mesh Replacements**   
Create an element for each SkinnedMeshRenderer or MeshRenderer that you are going to replace in the index. Select the mesh that you want to replace and under Renderer Reference, put the name of the mesh that you want to replace. The name can be found in the SurvivorRenderIndex file.  
If you don't add a mesh but put an index down, nothing will appear.   
If you don't put in a mesh replacement at all, the original mesh will render.  
In this example, Bandit's leg accessories won't appear, but his knife attack will use the default knife.

![][image39]

**Renderer Infos**  
Your materials. Same idea as the Mesh Replacements but instead of it being meshes, it's the material that each mesh is going to use. Ticking Ignore Overlays will make it so the mesh will not use certain visual effects like Plasma Shrimp or Personal Shield Generator.

![][image40]![][image41]

Now that the Definition is set up, we can finally finish up.

Go back to the Skin Mod Info file and select the element under Skins. Put your Def in there.

![][image42]

If you want to put multiple skins into one mod, make a new folder and skindef file and increase the skins element by 1 for every skin you want to add.

Now click this button and you're done\!

![][image43]

Just kidding. You want to test the mod first. A file explorer window will open with a .dll file in it. This is your mod and we're going to put it in game.

Open R2Modman and go to the settings. Click "Browse profile folder"  
![][image44]

Go to BepInEx \> plugins. You'll see a bunch of folders in there if you have other mods. Ignore them and put your .dll in the *plugins* folder. ![][image45]

note: If you don't see your BepInEx folder, there's a high chance you just made a new mod profile and R2Modman hasn't generated the folders yet. Open the modded game once and they should be there.

Run the game and see how it goes\!
