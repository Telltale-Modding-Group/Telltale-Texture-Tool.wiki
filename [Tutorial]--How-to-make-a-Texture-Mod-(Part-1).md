# How to make a Texture Mod (Part 1)

**Welcome to the tutorial on how to make a texture mod for** ***The Walking Dead Definitive Edition!*** **Yes, a lot to read and seemingly a lot of steps but it's not hard, trust me. I just detailed each step as much as I could.**

## Please Read

### A lot to read but it's the only this big chunk of reading to go through before we begin.

**This first part of the tutorial is for using the application and extracting/editing/converting the textures.** The [second part](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/wiki/%5BTutorial%5D--How-to-make-a-Texture-Mod-(Part-2)) of this tutorial is getting these textures working in-game and getting a mod file ready for distribution. **It's worth noting that before we begin, you must have your extracted .d3dtx textures ready. (NOT .dds textures, .d3dtx textures)**

**The reason for this** is that when exporting a texture from applications such as **[Telltale Explorer](https://quickandeasysoftware.net/software/telltale-explorer)** or even **[ttarchext](http://aluigi.altervista.org/papers.htm#ttarchext)** as a **.dds** or a different image format (like .png or even .jpeg) **is that the original header data from the d3dtx is discarded.** 

**When converting with this tool** (versus the other tools), the original **.d3dtx** header data is kept in a **.header** file. So when converting the **.dds** back to the original **.d3dtx** format this **.header** file that the tool generates is used/modified and merged back with the **.dds** texture to create the native **.d3dtx** format that the engine uses.

**With that said**, you can still extract the textures using **[Telltale Explorer](https://quickandeasysoftware.net/software/telltale-explorer)** or **[ttarchext](http://aluigi.altervista.org/papers.htm#ttarchext)** but the **RAW .d3dtx must be extracted**, do not convert/save as a different image format.

**It's also worth mentioning that you need to be mindful of the textures you select.** Typically *(unless you are an experienced texture artist)* you would only really need to be modifying the [diffuse textures](https://www.reallusion.com/iclone/help/iclone3/15_multiple_channel_texture_mapping/types_of_maps.htm). [Diffuse textures](https://www.reallusion.com/iclone/help/iclone3/15_multiple_channel_texture_mapping/types_of_maps.htm) are just the raw material/model colors and these textures typically have no suffix after them in their file names like _spec, _ink, _detail, _nm, etc. **For example, sk54_lee_head.d3dtx is a diffuse texture, however sk54_lee_head_spec.d3dtx is a specular texture.** These suffixes indicate and deal with other material properties like the [specularity](https://www.modding-forum.com/guide/17-diffuse-specular-and-normal-maps/) of a material, the [normal/bump map](https://en.wikipedia.org/wiki/Normal_mapping) of the material, or the ink/black lines on a material.

**In addition to extraction**, occasionally you may not find the texture you are looking for in the episode _texmesh archive. In the case of the definitive edition, the other place to look for these textures would be the main project archives. For season 1 for example, most of the common textures used are stored in ProjectSeason1_texmesh.ttarch2 archive.

**It's also recommended that you have an image editor ready to use.** If you are using **[Photoshop](https://www.adobe.com/products/photoshop.html)** *(which I use)*, you need to install **[this DDS plugin](https://software.intel.com/content/www/us/en/develop/articles/intel-texture-works-plugin.html)** to read/edit/save .dds textures. If you don't have Photoshop you can use **[Paint.NET](https://www.getpaint.net/)** which is a **free** image editing software with DDS support. I don't recommend GIMP as the built-in DDS plugin doesn't support the newer DDS files that this converter spits out and seems to break very easily. **[Paint.NET](https://www.getpaint.net/)** is a great alternative.

**Critical Note:** Once again it's very important to mention that a lot of **.d3dtx** textures have **[Mip Maps](http://archive.gamedev.net/archive/reference/programming/features/dxmipmap/mipmaps.gif)**, mipmaps are basically lower resolution textures that are embedded in the file and are used at a distance in the game engine to prevent [aliasing and artifacts](https://gdbooks.gitbooks.io/legacyopengl/content/Chapter7/mip1.png). **This is critical and important to keep in mind when saving these textures. The formats as well must be the same and cannot change.** Luckily this information is revealed to the user when extracting/converting the textures using this tool so you'll know when a specific texture needs to be in a specific format or requires mipmaps.

**Now with that out of the way let's begin.**

## Step 1/14 - Open the application

Fairly straightforward, just open the application.

![tut1](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut1.png)

## Step 2/14 - Browse for your Texture Folder

Go to the folder icon and click it to browse for your folder containing your **.d3dtx** textures.

![tut2](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut2.png)

## Step 3/14 - Select your Texture Folder

Go through file explorer and find the folder that contains your **.d3dtx** textures. Worth mentioning you can just have a single **.d3dtx** file in there or multiple. Once your folder is selected in the browser, just click **Select Folder**.

![tut3](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut3.png)

## Step 4/14 - Converting textures to .dds

Once you select your folder, the **Textures Directory section** will be populated with your **.d3dtx** files. The next thing to do here is to now convert these **.d3dtx** files into a **.dds** by clicking **Convert To DDS**. 

It's worth mentioning that as of v1.0.0 the application will freeze for a few moments, but it will not crash. Just let it run and the conversion will be complete.

![tut4](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut4.png)

## Step 5/14 - Browsing through the .dds textures

Once the application finishes converting the **.d3dtx** textures, it will remove the original **.d3dtx** textures from the directory and replace them with the extracted **.dds** texture file along with a **.header** file that contains the original d3dtx header **(DO NOT REMOVE THIS FILE)**. 

With this process complete you can now browse through the textures and find which one you want to modify.

![tut5](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut5.png)

## Step 6/14 - Picking the .dds texture to modify

Once you have picked your **.dds** file to edit, be sure to select it in the application like so, and before we move forward the next step is to look in the **Image Properties** section to know what to keep in mind when saving the texture after modification.

![tut6](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut6.png)

## Step 7/14 - Noting the Image Properties (IMPORTANT)

Look under the **Image Properties** section of the selected image you want to modify and note the information displayed. The **image resolution** needs to remain the same *(this will change in a later update)*. Not only that you need to pay attention most importantly to the **DDS Format**, and **Mip Map** info. 

If the texture has mipmap information. **Has Mip Maps** will be displaying True along with **Mip Map Count** which will display the number of mipmaps. Occasionally when saving a dds texture the mipmap count will change, **this is fine** and won't ruin the texture. We just want to make sure that when we modify and save the image, that our image editing software generates mipmaps and is also saving in the same compression type as the original.

![tut7](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut7.png)

## Step 8/14 - Opening the Texture Directory in File explorer

Once we have the information noted. To get the texture you can **right-click** on the File Browser in the **Textures Directory** section and click **Open Folder** to open the folder in File Explorer.

![tut8](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut8.png)

## Step 9/14 - Opening the Image in your editing software (can skip)

This step can be skipped but for some image editing software, like **[Photoshop](https://www.adobe.com/products/photoshop.html)** with **[this DDS plugin](https://software.intel.com/content/www/us/en/develop/articles/intel-texture-works-plugin.html)** it will ask for a prompt like this. It's self-explanatory but I'll describe it in a little more detail.

Checking the field here will load the different mipmap levels into **separate layers** in the image editor. You can do this however you need to keep in mind that when you are making changes to one layer you will need to do the same to each different mipmap layer which can get tedious. **For convenience and ease, I recommend leaving this off as we can generate mipmaps from the single texture later when saving, which is the next step.**

The same lessons will apply also if you are using **[Paint.NET](https://www.getpaint.net/)**.

**Note:** if you are editing an alpha texture it will ask if you want to load it in the alpha channel. Leave this off as the alpha channel will just be read as transparency in photoshop.

![tut9](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut9.png)

## Step 10/14 - Saving the modified Image in your editing software (IMPORTANT)

In this case, we are still using **[Photoshop](https://www.adobe.com/products/photoshop.html)** with **[this DDS plugin](https://software.intel.com/content/www/us/en/develop/articles/intel-texture-works-plugin.html)** but the information I will describe here can be applied to a different image editing software with DDS support.

Worth noting here that the modified image here is the same resolution as the original.

- The **texture type** indicates if the image is simply a **Color** image, or if the image as both color and an alpha channel. If you are editing an image with an alpha channel you need to make sure this is set to **Color + Alpha**.
- The **compression type** indicates the **format** in which the texture will be saved as. **If you were paying attention**, the format here we are saving as is a **DXT1** which was the format from the original texture. It's noted below the dropdown that it's a DXT1 compression type as well.
- The **mip maps** indicate the options for mipmaps. **Once again if you were paying attention**, we need to make sure on the bottom that we are auto-generating our mipmaps. This is important as the original image had mipmaps, so we will generate this image with mipmaps.

Minor note: If your application is giving an error indicating that it can't save the file because it's being used by another process, it's because the Texture Mod Tool is using it so just be sure to close it and then try saving the file again.

![tut10](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut10.png)

## Step 11/14 - Opening the Texture Mod Tool application and viewing/verifying the texture

Once we have our final modified texture, we will return to the application to view and verify the texture. We can see that the image dimensions are the same, the format is also the same and along with that the texture has mipmaps as well. The mipmap count did grow compared to the original however this is okay, the important thing here is that the image has mipmaps.

![tut11](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut11.png)

## Step 12/14 - Converting the textures back into a D3DTX format

After we finished verifying our texture data and information we can now start the conversion process of putting these back into their native **.d3dtx** format. Simply click the **Convert To D3DTX** button in the **Textures Directory** section.

![tut12](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut12.png)

## Step 13/14 - Selecting the folder where our D3DTX textures will be stored

Once we click the **Convert To D3DTX** button in the **Textures Directory** section it will ask you what folder to save the modified textures into. Simply select an empty folder and click **Select Folder**. Once again as of v1.0.0 the application will freeze for a moment as it begins to convert the textures into a **.d3dtx** format.

![tut13](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut13.png)

## Step 14/14 - Conversion Complete

Once the conversion is complete, the application will automatically open file explorer to the folder in which your modified textures were saved to. In this case, we can see all of our converted textures and I have selected the main texture that I modified.

![tut14](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/tut14.png)

# [Part 2](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/wiki/%5BTutorial%5D--How-to-make-a-Texture-Mod-(Part-2))

**This next section is where we will sort of split off because how one would go about this can vary. You can still follow along just by clicking Part 2, but there are two ways we can now integrate this modified texture back into the game.**

**[Part 2](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/wiki/%5BTutorial%5D--How-to-make-a-Texture-Mod-(Part-2))** describes how to do it the easy way where we use **[Telltale Script Editor](https://github.com/Telltale-Modding-Group/Telltale-Script-Editor)** to build the textures into a custom .ttarch2 archive, and this can either added in manually or can be added in using the **[Telltale Mod Launcher](https://github.com/Telltale-Modding-Group/TelltaleModLauncher)**. **We recommend it this way** as it's non-destructive to the game files, and distribution of this mod is made much easier as the **[Telltale Script Editor](https://github.com/Telltale-Modding-Group/Telltale-Script-Editor)** builds the final mod into a .zip file that is compatible with the **[Telltale Mod Launcher](https://github.com/Telltale-Modding-Group/TelltaleModLauncher)**.

The other way involves using **[ttarchext](http://aluigi.altervista.org/papers.htm#ttarchext)** which is a console application and will require you to manually extract the archive, replace the texture file, repack the archive, and replace the original archive with the modified one. This is an acceptable option, However, it is destructive to the game files and distribution would require you to send the whole archive which can get difficult fast as txmesh archives happen to be the biggest ones in size in the game files.

**So on to Part 2 where we build this texture into a mod ready file!**

For the record, the final result after integrating it into The Walking Dead Definitive Edition (and part 2 will describe how to get the mod built/tested/ready).

![result](https://github.com/Telltale-Modding-Group/DDS-D3DTX-Converter/blob/main/tutorial-screenshots/result.png)