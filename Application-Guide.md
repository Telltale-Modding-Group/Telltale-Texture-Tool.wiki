|[[Home]]|
|---|

# Application Guide

This page is meant to introduce users to the software's UI. The application window is resizable, and each column section can be scaled as well to suit your viewing needs.

![Main Thumb](https://github.com/Telltale-Modding-Group/Telltale-Texture-Tool/blob/main/Docs/tutorial-screenshots/mainThumb.png)

---
## Top Menu Bar

![ui-guide1](https://github.com/Telltale-Modding-Group/Telltale-Texture-Tool/blob/main/Docs/application_guide/top_menu_bar.png)

- `Open Folder` - It opens a folder explorer dialog window where you select the folder that contains your extracted textures.
- `Save` - Save the selected file to a location.
- `Add` - Add a file to the directory that is opened.
- `Delete` - Delete a file from the directory that is opened.
- `Help -> Help` - Opens the GitHub documentation.
- `Help -> About` - Opens a dialog window with information about the software.

---
## Left Column Section

#### File Browser
![ui-guide2](https://github.com/Telltale-Modding-Group/Telltale-Texture-Tool/blob/main/Docs/application_guide/file_browser.png)

This section contains a simple file browser for selecting and viewing all of your texture files, JSON files and folders.
- `Current Directory` - Displays the currently selected folder path.
- `Go One Directory Up Button` - When clicked, the current directory level goes up by one level.
- `Refresh Directory Button` - Refreshes the `file browser`.
- `File Browser`  - A file explorer which displays `D3DTX`, `DDS`, `TGA`, `PNG`, `JPEG`, `BMP`, `TIFF`, and `JSON` files, as well folders (they do not have a file type). 

> [!WARNING]
> Despite the app allowing you to select multiple files, only the selected/highlighted file will be converted. To convert multiple files at once, please go to [this section](#Conversion-section).

Inside the `File Browser`:
- `Double clicking on a folder` - Opens the folder in Telltale Texture Tool.
- `Double clicking on a file` - Opens the file with its preferred software.

#### Context Menu (Right-click Menu)
![ui-guide4](https://github.com/Telltale-Modding-Group/Telltale-Texture-Tool/blob/main/Docs/application_guide/context_menu.png)

- `Open File` - Opens the file with its preferred software.
- `Open Folder` - Opens the selected folder inside the application.
- `Open in Explorer` - Opens the current directory in a `File Explorer.
- `Add File` - Same functionality as `Add Button`.
- `Refresh Directory` - Same functionality as `Refresh Directory Button`.
- `Delete File` - Same functionality as `Delete Button`.


---
## Middle Column Selection

#### Image Preview

This section contains an image viewer. It displays all supported image formats. Additionally, there are `mip` and `face` sliders, which allow you to view them.

There is also `Pan and Zoom` feature, which means you can zoom in/out using your scroll wheel, and move around by dragging. The camera resets when you change your selected file.

![ui-guide5](https://github.com/Telltale-Modding-Group/Telltale-Texture-Tool/blob/main/Docs/application_guide/image_preview.png)

---
## Right Column Selection

#### Image Information
![ui-guide7](https://github.com/Telltale-Modding-Group/Telltale-Texture-Tool/blob/main/Docs/application_guide/image_information.png)

This section displays the properties of the currently selected texture.

- `File Name` - The file name of the image.
- `Image Name` - The name of the texture. If the file is `D3DTX`, its embedded name will be displayed.
- `Pixel Width` - The width of the image.
- `Pixel Height`- The height of the image.
- `Surface Format` - The surface format of the texture.
- `Color Space` - The color space of the surface format. If it displays `Unknown`, assume it is `Linear`.
- `Mip Count` - The number of texture mip levels. The minimum number is 1.
- `Array Size` - The number of textures inside the file. The minimum number is 1.
- `Has Transparency` - Indicates if the surface format supports transparency.
- `Alpha Mode` - Indicates the alpha mode of the texture.
- `Texture Layout` - Displays the layout of the texture.

More information can be found [here](https://github.com/Telltale-Modding-Group/Telltale-Texture-Tool/wiki/General-D3DTX-Information) and [here](https://github.com/Telltale-Modding-Group/Telltale-Texture-Tool/wiki/Surface-Formats).

#### Advanced Options
![ui-guide7](https://github.com/Telltale-Modding-Group/Telltale-Texture-Tool/blob/main/Docs/application_guide/advanced_options.png)

This section contains advanced settings.

- `Select Game` combobox - If you choose a title, the converter will automatically try to use the `D3DTX` version for that title. `Default Mode` automatically detects the version, but it can be slow.
- `Legacy Console` checkbox - If checked, that means the texture is from an older console game.
- `Auto Compression` - Automatically applies `BC1` or `BC3` compression to the textures.
- `Auto Normal Maps` - Applies some specific normal map effects to make them compatible for Telltale games.
- `Generate Mips -> Automatic` - Automatically generate the maximum amount of mips.
- `Generate Mips -> Manual` - Choose the number of generated mips. Use for console and mobile platforms.
- `Enable Swizzling` - Allows you to swizzle/deswizzle console textures from the selected platform.
- `Enable Effects` - Allows you to apply image effects to the image. The effects are mainly used for normal maps.
- `Create Normal Map` - If checked, it creates a normal map from the image. Currently, it is not reliable - I recommend using other `Normal Map` tools like `NVIDIA Texture Tools`.

#### Conversion Section
![ui-guide6](https://github.com/Telltale-Modding-Group/Telltale-Texture-Tool/blob/main/Docs/application_guide/conversion_panel.png)
- `From` and `To` - convert `From` one format `To` another.
- `Choose Output Directory Checkbox` - A checkbox if you want to specify the path when converting.
- `Convert Button` - Converts the texture into the chosen format.

> [!IMPORTANT]
> Batch conversion is supported. Folders can be treated as files. Simply click on a folder in the `File Explorer`. The `From` and `To` comboboxes will list all available file type options. The `From` is the files that you are converting, while `To` is the file type they are converted to. E.g. - in the following screenshot I have selected the `ui` folder containing TWDS2 textures, and I want to convert them from `D3DTX` to `DDS`, which I have selected in the respective `From` and `To` combobox. Finally, click on convert. A message will appear whether it was successful or not.
> ![bulk conversion screenshot](https://private-user-images.githubusercontent.com/22393274/378765788-943c9148-5890-4386-a79d-981668740675.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzAyMjA1ODUsIm5iZiI6MTczMDIyMDI4NSwicGF0aCI6Ii8yMjM5MzI3NC8zNzg3NjU3ODgtOTQzYzkxNDgtNTg5MC00Mzg2LWE3OWQtOTgxNjY4NzQwNjc1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDEwMjklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQxMDI5VDE2NDQ0NVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTAzNmM0ZmI3MTViMTQwNDQ1NGYwYmVmMmVmNWNkZDk1MzVlMmE1N2Y2ZTA0NzNiNTdiMTFkNzFmZjg1MmY0Y2QmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.8hy-E3kkI4-U4728m8lYwLJeZyVCoBM4_awo74rwZKo)


---
## Debug Information
When you click on `Debug Information`, you will see additional information about the texture. Useful for low-level debugging.

Examples:

The D3DTX variant of the texture:

![ui-guide8](https://github.com/Telltale-Modding-Group/Telltale-Texture-Tool/blob/main/Docs/application_guide/debug_information_d3dtx.png)

The DDS variant of the texture:

![ui-guide9](https://github.com/Telltale-Modding-Group/Telltale-Texture-Tool/blob/main/Docs/application_guide/debug_information_dds.png)
