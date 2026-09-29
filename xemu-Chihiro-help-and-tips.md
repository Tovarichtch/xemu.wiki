Xemu Chihiro fork by Tovarichtch

# Initial setup

Create a folder to place your Chihiro BIOS files in. MAME's BIOS works great (chihiro.zip) but you need to extract the .zip file and place those files into the folder NOT the .zip. The BIOS files are labelled as you need them in the settings, here is a quick list of what you need: 

* chihiro_xbox_bios.bin
* fpr21042_m29w160et.bin
* ic10_g24lc64.bin
* ic11_24lc024.bin
* pc20_g24lc64.bin
* ver1305.bin <---- This is the DIMM Board network firmware

Startup Xemu and click Settings... and go to the System section. Under the Files tab you can then direct the emulator where to look for your Chihiro and/or Xbox files.

In the General section of the settings menu, you can set the Games directory also to look for your .bin files. A reboot of the emulator is required for the game to change. 

Controls can be changed in the Chihiro section also. Each game has their own profile for their own unique controls.

Reboot the emulator and the Chihiro boot screen will appear

To load a game, click on Machine in the top left of the screen and click Load Disc... this will take you to your game directory. Make sure to look for the Chihiro netboot images and not Disc Image Files! Once you have selected your .bin go ahead and reboot the emulator.

Gundam and OutRun 2 SP require the DIMM Board network firmware to boot. MAME has this as seganetw.zip. Extract and select it in the System menu alongside your other Chihiro files.

Setup complete! Enjoy and have fun!

# Creating game files

To play Chihiro games, you will need a Chihiro Netboot Image (.bin) To do so you can use the link https://github.com/Tovarichtch/chihiro-netboot to create it.

# First play performance

Xemu will save and load Shaders used in-game on your first playthrough. It is entirely normal for some small hitches and stuttering and these will stop happening on subsequent playthroughs. This is on a per game basis so each game's first playthrough will experience some mildly before being butter smooth.

# Calibrating Guns and Steering Wheels

The Light Gun games and Wangan Midnight Maximum Tune 1&2 require calibration in the Chihiro Test menu. To do this, press your Test menu button (default is 0) and use the Service button (default is 9) to scroll to Enter Game Test. Once inside, for The House of the Dead III it is Gun Setting and for Ghost Squad and Virtua Cop 3 it is Gun Adjustment. House of the Dead III calibrates each player separately and requires you to shoot at the crosshairs as instructed. Virtua Cop 3 and Ghost Squad require you to shoot five different points on the screen. Shoot the top dot and then use the Service button to scroll down to the next option and repeat until all five buttons have been shot. Once you have done this, simply leave the test menu and go back to the game. The guns are now calibrated!

For the Wangan games, in the Game Test Menu it is located in I/O TEST, then in GO TO [I/F] INITIALIZE. Once inside this menu make sure to not touch any controls and press the Test button, it will say INITIALIZE SET OK! and you will be taken to the Switch test. From here you should see that your controls are now properly calibrated and will need to press Service AND Test together to exit and return back to the game.

# Card Reader

Ghost Squad, Wangan Midnight Maximum Tune 1&2 and Gundam Battle Operating Simulator all support the in-game card system.

To create your card, Ghost Squad and Gundam require you to insert your card with the C button (or whatever you have bound it too) Wangan requires you to purchase one and then that will be saved as your card in Settings... Chihiro and then Card Reader. For Ghost Squad, Player 2's button to insert card by default is V (or whatever you have bound it too)

After you have done this, the card you have created will be saved for that game, and when you press your insert card button will read your saved card.

On Windows, cards can be found in C:\youraccount\youruser\AppData\Roaming\xemu\xemu\cards. You can create your own named card if you wish by simply creating a .txt file then changing it's file extension to .bin. Then you can load this card by using Settings... Chihiro and then Card Reader, then point it to where the file is located. This can also be used to load a different card if you wish!

If you would like to skip the grind, get a head start or even reset your progress! You can use DogeHiro to edit your Ghost Squad card. https://github.com/Tovarichtch/dogehiro

# Snapshots

You can create save states known as "Snapshots" to instantly pick up where you left off! Each game has it's own four slots and can be used by pressing SHIFT+F5 through F8. Then to load this Snapshot, simply press F5 through F8 depending on which Snapshot slot you used.

# Light Gun

You can use up to two Light Guns here, to do so go to Settings... Chihiro and then Light Gun. If you want rawinput then tick the box to enable it. In this section you can also select a crosshair for each player in either PNG, JPG or BMP. If you have a Sinden light gun, then you can also enable a border with the toggle! After this, go to the top and click Devices, besides the Game tab, still in Chihiro settings. The pointer for Player 1 and 2 is the aim of the gun, so use the drop down box there to select the gun you'd like for each player.

Ghost Squad and Virtua Cop 3 will reload when you point your cursor off-screen. For The House of the Dead III, you need to use the pump button to reload. Ghost Squad and Virtua Cop 3 have a "Manual Reload" button which mimics pointing your cursor off screen, useful on Mice and Controllers.

Want to play without your mouse pointer being in the way and stop the top bar constantly being up? Press F3 to toggle light gun mode and stop this from happening! Pressing F3 again will disable this mode.

# Sound and DSP

Xemu at base does not have Real-time DSP processing making some games sound a bit flat or uneven. If you have a powerful enough CPU, you can enable the DSP to much more accurately emulate the sound of the hardware. You can enable this in the Settings then Audio tab. Do not use if it makes framerates unplayable for you on your hardware.

# Chihiro Type

A warning for the Board type settings in Settings... Chihiro and Arcade Settings. The House of the Dead III and Crazy Taxi: High Roller REQUIRE Type 1 and will NOT boot on Type 3. Recommend to leave this on Auto to avoid any issues.

# Retail Xbox games & Light Gun support

Retail Xbox games can be played on this fork, however, due to experimental performance settings, some games that are normally playable on Xemu may not work. This is designed to be primarily for Chihiro games and Xbox games are entirely experimental. The House of the Dead III (Xbox) and Silent Scope Complete can be played with a light gun. 

To do so, go to Settings... and then Input. In port 1 set Emulated Device to Light Gun and your "Aims With" device to your gun or your mouse. Input device should be set to Keyboard and you can bind your Start and Back buttons here. If you are using a Mouse, left click should be the trigger and right click should be button "B". For actual light guns, this should be the same. Your trigger will be the trigger and your reload button will be button "B". For Start and Back, set those to what your gun mimics with the Keyboard, for example, RetroShooters have one button as "1" and a second button as "5".

Because of the way Xemu has this handled, you can only use one light gun at a time.

⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡟⠋⠈⠙⣦⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⠤⢤⡀⠀⠀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡇⠀⠀⠀⠈⢇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡠⠞⠀⠀⢠⡜⣦⠀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡃⠀⠀⠀⠀⠈⢷⡄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡠⠊⣠⠀⠀⠀⠀⢻⡘⡇
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢠⠃⠀⠀⠀⠀⠀⠀⠙⢶⣀⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⡠⠚⢀⡼⠃⠀⠀⠀⠀⠸⣇⢳
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣾⠀⣀⠖⠀⠀⠀⠀⠉⠀⠀⠈⠉⠛⠛⡛⢛⠛⢳⡶⠖⠋⠀⢠⡞⠀⠀⠀⠐⠆⠀⠀⣿⢸
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣼⠇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠻⣦⣀⣴⡟⠀⠀⢶⣶⣾⡿⠀⠀⣿⢸
⠀⠀⠀⠀⠀⠀⠀⠀⢀⣤⠞⠁⠀⠀⠀⠀⠀⠀⠀⠀⡠⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠻⣏⠀⠀⠀⣶⣿⣿⡇⠀⠀⢏⡞
⠀⠀⠀⠀⠀⠀⢀⡴⠛⠀⠀⠀⠀⠀⠀⠀⠀⢀⢀⡾⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠘⢦⣤⣾⣿⣿⠋⠀⠀⡀⣾⠁
⠀⠀⠀⠀⠀⣠⠟⠁⠀⠀⠀⣀⠀⠀⠀⠀⢀⡟⠈⢀⣤⠂⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⠙⣏⡁⠀⠐⠚⠃⣿⠀
⠀⠀⠀⠀⣴⠋⠀⠀⠀⡴⣿⣿⡟⣷⠀⠀⠊⠀⠴⠛⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠙⠀⠀⠀⠀⢹⡆
⠀⠀⠀⣴⠃⠀⠀⠀⠀⣇⣿⣿⣿⠃⠀⠀⠀⠀⠀⠀⠀⠀⢀⣤⡶⢶⣶⣄⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡇
⠀⠀⣸⠃⠀⠀⠀⢠⠀⠊⠛⠉⠁⠀⠀⠀⠀⠀⠀⠀⢲⣾⣿⡏⣾⣿⣿⣿⣿⠖⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢧
⠀⢠⡇⠀⠀⠀⠀⠈⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠈⠛⠿⣽⣿⡿⠏⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡜
⢀⡿⠀⠀⠀⠀⢀⣤⣶⣟⣶⣦⣄⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡇
⢸⠇⠀⠀⠀⠀⣿⣿⣿⣿⣿⣿⣿⣿⣧⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡇
⣼⠀⢀⡀⠀⠀⢷⣿⣿⣿⣿⣿⣿⡿⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢠⡇
⡇⠀⠈⠀⠀⠀⣬⠻⣿⣿⣿⡿⠙⠀⠀⢀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣼⠁
⢹⡀⠀⠀⠀⠈⣿⣶⣿⣿⣝⡛⢳⠭⠍⠉⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢰⠃⠀
⠸⡇⠀⠀⠀⠀⠙⣿⣿⣿⣿⣿⣿⣷⣦⣀⣀⣀⣤⣤⣴⡶⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣰⠇⠀⠀
⠀⢿⡄⠀⠀⠀⠀⠀⠙⣇⠉⠉⠙⠛⠻⠟⠛⠛⠉⠙⠉⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡰⠋⠀⠀⠀
⠀⠈⢧⠀⠀⠀⠀⠀⠀⠈⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⠞⠁⠀⠀⠀⠀
⠀⠀⠘⢷⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⠞⠁⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠱⢆⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⡴⠋⠁⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠛⢦⣀⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⣠⠴⠟⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠀⠀⠈⠛⠲⠤⣤⣤⣤⣄⠀⠀⠀⠀⠀⠀⠀⢠⣤⣤⠤⠴⠒⠛⠋⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀

I wonder what this would be if I copied and pasted it into a text file... He is always watching you...