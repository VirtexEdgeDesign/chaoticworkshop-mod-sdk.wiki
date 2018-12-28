# Download
First you need to download the Mod Sample from this [Github Repo](https://github.com/VirtexEdgeDesign/chaoticworkshop-modkit). 

# Prerequisites
The following are needed for this sample:
* Visual Studio
* MonoGame

Search the web to download the appropriate versions of each of these software for your platform.

# Configure the Sample
Now that we have all the pre-req's ready, we can open up the sample. The sample is very basic which shows how to register new sandbox entities within a groups. It also references the Chaotic Workshop SDK nuget package, so that you'll get updated SDK as the game updates!

Now we must configure two json files to be able to test our mod.

## Mod Config
The first json is the **[modconfig.json](https://github.com/VirtexEdgeDesign/chaoticworkshop-modkit/blob/master/ChaoticWorkshopModKit/modconfig.json)** file that's included in the project. It should look something like this:
``` javascript
{
  "ID":0,
   "File":"ChaoticWorkshop.Mods.Template.dll",
   "Name":"Test Bed Mod Upload Test",
   "Description":"This is a basic mod test",
   "Author":"Virtex Edge Design"
}
```
This file is used to setup the appropriate data when it's uploaded to the Workshop. **Note** The `ID` tag should be kept as `0`. This will be set by the game when you first upload your game. If you re-set this to 0 after uploading the mod, then a new ID will be given.

## Mod Debug Launcher
When debugging your mod, Visual Studio will launch a program called 'DevModLauncher.exe' which will pass the appropriate launch parameters to Chaotic Workshop to help test the mod. Go to `Properties > Debug` and make sure that `Start External Program` is selected. You'll need to make sure that Visual Studio can find your DevModLauncher.exe file in the ChaoticWorkshop Nuget Package 'tools' folder. If not, click 'Browse' and navigate to the appropriate location.

![](https://i.imgur.com/NRFf5Pe.png)

Once that is set up, we'll need to set up the **[launchConfig.json](https://github.com/VirtexEdgeDesign/chaoticworkshop-modkit/blob/master/packages/Virtex.ChaoticWorkshop.ModSDK.0.9.1-beta/tools/launchConfig.json)** in the same folder. This folder points to your Chaotic Workshop install along with any additional launch parameters. The config should read something similar to this:
```javascript
{
  "dir": "C:\\Program Files (x86)\\Steam\\steamapps\\common\\The Chaotic Workshop",
  "exe": "The Chaotic Workshop.exe",
  "args": "-w 1280 -h 720"
}
```
# Debugging
Now that we've ensured the Sample and Mod Launcher properly configured, we can test the Sample. Click start in Visual Studio. This will launch the DevModLauncher in a command window:

![](https://i.imgur.com/gRzDLSC.png)

This will then start Chaotic Workshop from it's Steam install location and run any std output through the same DevModLauncher Command window from earlier:

![](https://i.imgur.com/fchNRMv.png)

Chaotic Workshop will open up to the main menu. Select `Sandbox`

# Testing Your Creation
You can confirm that everything has worked by checking the upper left corner for green text which displays which debug `*.dll's` are currently being used. 

![](https://i.imgur.com/32iB7NC.png)

Open up the 'Toolbox' and scroll down to the bottom. You can then find the new Mod Items!

![](https://i.imgur.com/Dg3MreS.png)

# Next Steps
It's incredibly easy to create Mods for The Chaotic Workshop, and to test them right there. The game uses Farseer Physics which there are a number of [samples](https://weblogs.asp.net/bsimser/farseer-tutorial-for-the-absolute-beginners) for across the web to pull inspiration from such as the '[Test Bed already ported to MonoGame](http://community.monogame.net/t/farseer-physics-engine-testbed-port-to-monogame-3-6/9113)'. So get creating!