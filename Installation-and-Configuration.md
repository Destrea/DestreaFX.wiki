# Installing ReShade
ReShade is a generic post-processing injector for games and video software developed by crosire. Put simply, shader effects to modify the visual output of the game before it gets displayed to you.

To install ReShade, head [here](https://reshade.me/#download) and download the `ReShade with full add-on support` option. My Edge Detection and Outlines shader **depends** on this version to work properly.

During install, it will warn you that you may be banned from multiplayer games for using the version with full add-on support. This can be ignored. As mentioned in the FAQ, the Final Fantasy XIV community team has explicitly stated that using ReShade does not violate Terms of Service, and is not a bannable offense. [Refer here](https://forum.square-enix.com/ffxiv/threads/86742-ENB-Injector-for-FFXIV-%28wip%29?p=1408111&viewfull=1#post1408111) for that community team forum response.

When prompted for an exe or application to attach to, select `ffxiv_dx11.exe`.

## Downloading DestreaFX
After installing ReShade, you'll want to head to the [releases](https://github.com/Destrea/DestreaFX/releases) section, to download the latest release of my effects.
Then you'll extract the contents anywhere, to find a folder that contains the ReShade preset `DestreaPreset.ini` and a `Shaders` folder containing the two .fx files.

## Installing DestreaFX
If you have installed Final Fantasy XIV through steam:
Navigate to the Final Fantasy XIV folder in your steam directory. This is often found on windows here: `C:\Program Files (x86)\SquareEnix\FINAL FANTASY XIV\game`

If you have installed Final Fantasy XIV through their own launcher:
Navigate to the Final Fantasy XIV folder installed by their launcher, often found on windows here: `C:\Program Files (x86)\SquareEnix\FINAL FANTASY XIV\game`

Once you've navigated to the game folder, you'll find that ReShade added two new folders here, being `reshade-presets` and `reshade-shaders`.
To install DestreaFX, you'll want to place the `DestreaPreset.ini` into the `reshade-presets` folder, and copy all of the shader .fx files into the `reshade-shaders` folder.

## In-Game configuration
Next, you'll want to launch the game to finish the setup. While the game is launching, you should see a ReShade overlay at the top telling you which hotkey to press to open the ReShade overlay menu. The default keybind is the `Home` key. After its open, you can either follow the tutorial it gives, or skip it. Afterwards, you can open the preset drop-down menu towards the top of the menu, and select the DestreaPreset.ini file. 

<img width="930" height="702" alt="Preset Configuration Image" src="https://github.com/user-attachments/assets/c06cccee-329f-4a93-a958-2cf9d7a6d8e2" />

This preset will be pre-configured with some default settings to get you started!

Lastly, with Final Fantasy XIV's Dawntrail expansion, the game received a graphical update. Because of this, it's depth buffer was reversed. To accommodate this, you'll need to add the ReShade global preprocessor definition `RESHADE_DEPTH_INPUT_IS_REVERSED` setting the value to `1`, like in the image below:
<img width="948" height="709" alt="Preprocessor Configuration Image" src="https://github.com/user-attachments/assets/88a8cd9c-4b65-4c11-9810-400e863db920" />

## Troubleshooting
`The DestreaFXPreset.ini change didn't enable any effects!`
* ReShade isn't able to find the shaders that the presset is looking to enable. Return to the "Installing DestreaFX" section above and ensure that everything is placed correctly.
`The EdgeDetection shader doesn't do anything!`
* You likely didn't install the "ReShade with full add-on support". Please [uninstall ReShade](https://guides.martysmods.com/reshade/uninstalling/manualuninstall), and return to the "Installing ReShade" section at the top, to install the correct version.