# Extra

This section is dedicated to everything that could be useful but only in niche circumstances.

---
### Material Explaination

<details> 
<summary>HGStandard</summary>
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

</details>

---

### Troubleshooting

**The skin is showing up in the selection screen but it's invisible**  
>It's probably an armature problem. Check your Blender version and make sure it's the one that's listed in this guide.

**Something Wicked Syndrome**  
Looking like this?

![][image56]  
> Uncheck Convert Units in Unity.

> Modded characters may also have strange proportions(looking bloated in game), and that will require you to mess around with the scale factor, which can be found in the imported FBX.

**Acrid and MUL-T are huge in Unity**  
This is normal\! Keep going\! It shouldn't affect the final model in game. They are just special \<3.

**How do I get rid of Railgunner's lights and backpack screen?**  
Make sure to Game Object Activations.

**Can you make translucent textures?**  
yes, by default it HGstandard shader uses alpha in this manner and has a cutout option. if youre referring to glass-like, i suggest do refer to the items in the logbook item preview using **MaterialInspector mod**.

Best of luck to anyone who tries making skins. I hope to see more skins out in the wild in the future\!