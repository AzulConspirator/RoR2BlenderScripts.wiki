## Step 4 \- Tweaking

Chances are the skin is not looking exactly how you had hoped, which is normal. Before this point is basically a shot in the dark. Once the skin is in the game you can finally start making edits to values in your materials.

![][image46]![][image47]

First thing to do is jump into a run and look at the skin in-game instead of the character select screen. The select screen has trouble with rendering skins and will frequently cause meshes to go missing. As long as the mesh appears in a run, that's all that matters. If you're happy with how it looks in game, then great\! You're done. 

### Modding Tools and Debugging
there's *many* tools you can use to help you get your skin to look exactly how you want it to.

![][image48]

**RuntimeInspector \+ RuntimeMaterialInspector**  
*These mods let you edit properties of the skin*, like the specularity or emission, while in game. Search for the index name(i.e. Mage for Artificer) and look through the settings on the right until you find the spot where the materials are listed in a numbered dropdown. Make sure you take a screenshot of your adjustments because they aren’t saved in your .dll. It also uses a 0-255 scale for RGB rather than the 0-1 that Unity does.

**Photo Mode Plus**  
For survivors like Void Fiend who refuse to look at the camera, this mod lets you see the front of your survivor.

**Aerolt**  
Debugging tool that lets you swap to specific stages and check your skin in different shaders. Has other useful tools like item spawning and disabling enemies.

**BadAssEmotes**  
I'm not joking. If you're not sure that your weights are problematic, use this mod to see how good or bad of a job you did. It's helped me a *lot* with fixing broken weights and also taking some awesome screenshots for Thunderstore.

> [!Important]
> Remember to rebuild the .dll every time you make changes, and to replace the .dll in your plugins folder\!

## Step 5 \- Uploading to Thunderstore

There are certain documents you need before creating a mod. Documentation is found [here](https://thunderstore.io/package/create/docs/).  
There is also a markdown previewing tool to see what your README will look like on Thunderstore before publishing [here](https://thunderstore.io/tools/markdown-preview/).

Make sure you zip the files themselves and not the folder that the files are in.

*Don’t forget to actually put your mod’s .dll file in the zip file when you create it.*

When updating your mod, make sure you edit the version number in your manifest.json and changelog accordingly. Rezip your files and upload it in the same spot you first uploaded your mod in. 