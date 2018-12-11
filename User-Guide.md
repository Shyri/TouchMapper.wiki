Before starting you need to know you'll need an additional way to control your Android TV device other than the gamepad that will be mapped to touch events and will , if you have a TV remote that can send CEC commands to TV that's enough. If you don't have any other way to control it I'd recommend you use [Vysor](https://www.vysor.io/) that will let you control the whole device from your computer, and also will come handy to create mapping config files.

## Initial Setup:
* Before starting check you should have ADB installed [link to install adb].
* Once you have adb installed you need to enable development tools in your Android TV box
* (Screenshot)
* Download the latest version apk [here](https://github.com/Shyri/TouchMapper/releases)
* After installing it in your device you need to navigate Settings->Keyboard->Manage Keyboards
* Search Touch Mapper and enable it.
* Now download Touch Mapper Launcher [here](https://github.com/Shyri/TouchMapperLauncher)
* And you are ready to go
- How To operate:
This part of the guide assumes you are going to you use either one of the provided mapping configuration files or you made your own. If you don't have it and want to make one jump to (link to Mapping file format)

Before starting you need to know you'll need an aditional way to control your Android TV device other than the gamepad that will be mapped to touch events and will , if you have a TV remote that can send CEC commants to TV that's enough. If you don't have any other way to control it I'd recommend you use Vysor (link to Vysor) that will let you control the whole device from your computer, and also will come handy to create mapping config files.

You want to write down the device's IP since you'll need it soon. You can do this by entering network settings, check the current Network connection and the IP will be shown.

Ok now you can run Touch Mapper application, use the 'Select Input Method' button and select Touch Mapper. From this point your Gamepad Input is captured by the Touch Mapper but it will not simulate touches yet. You still can use the back and home buttons in the gamepad to navigate in Andrdroid but you'll need other way to get to the game. 

Now in your computer launch the Touch Mapper Launcher. Select the mapping config file and input the IP of the device, then click connect.
After some few logs it should say something like 'Server connected', and this is it, now your game input will map to touch events specified by the mapping config file.

Whenever you are done you should close the Touch Mapper Launcher, and then in the Android TV device you should use your extra controller or Vysor to open Touch Mapper app again, use the 'Select Input Method' button and select 'Leanback keyboard' (or something similar). And your device is back to normal. Gamepad input will now work as usual.

- Mapping file format
In order to work, Touch Mapper needs a mapping config file. It will tell which gamepad input maps to what kind of touch events and where in the screen. You can find config files for several games [here]. If the game you want to play is not there you'll need to make your own config file. In this tutorial you'll learn how I did to map a game step by step.


- TAP Mapping:
	The most basic kind of mapping is the type "TAP". This represents a normal tap (touch and lif the finger) in a particular place in the screen (x and y coordinates). So we add a new mapping, like the example below:
	[Example with tap mapping]
	"type" is going to tell the mapp which type of mapping is it going to be, in this case "TAP".
	"x" and "y" are the coordinates in which the tap event will be simulated
	"keyCode" is the key code

- Circle Mapping
	This is suitable to map a normal circular joystick 

- How to map a game
[Example with space game]:

