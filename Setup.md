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

# Testing & Debugging Your Mod

Testing your mod requires setting a few post-build steps in Visual Studio. Since your Mod is a `*.dll`, it can't run on it's own. Instead we'll have Visual Studio start The Chaotic Workshop and then pass some command line arguments to it.

First, right click your project in Visual Studio, click on `Properties` and navigate to the `Debug` tab.

Now you want to fill in the following information:

![](https://i.imgur.com/ydB0CRn.png)

## Start Action
Make sure the **Start Action** is set to _Start external program:_ and point it towards the exe of `The Chaotic Workshop`. Chances are it's located at

`C:\Program Files (x86)\Steam\steamapps\common\The Chaotic Workshop`

## CMD line Args
Next enter the following command line arguments:

`-dev` : Places Chaotic Workshop into 'Debug' mode so that you can test mods without having to instsall them.

`-mod [path/to/your/mod.dll]` : The next argument specifies the location of your mod dll. this is most likely the `bin/Debug` folder of your project.

### Optional CMD Args

`-fps` : Starts the FPS tool at start.

`-tr` : Starts the Time Rule graph to show Draw, Physics & Update times.

## Working Directory

It's also recommended to put the Working Directory to be the same as the Chaotic Workshop exe.

# Running

Now that you have Visual Studio configured properly, click `Play` in Visual Studio and Chaotic Workshop shoudl start up with some green text in the top left corner showing that it's in debug mode and that your Assembly has been loaded.

![](https://i.imgur.com/dnX74X0.png)

Now click on `Sandbox` in the main menu and check that your new items have been loaded.

![](https://i.imgur.com/Dg3MreS.png)

Congratulations, you've created your first Chaotic Mod!

# Next Steps
It's incredibly easy to create Mods for The Chaotic Workshop, and to test them right there. The game uses Farseer Physics which there are a number of [samples](https://weblogs.asp.net/bsimser/farseer-tutorial-for-the-absolute-beginners) for across the web to pull inspiration from such as the '[Test Bed already ported to MonoGame](http://community.monogame.net/t/farseer-physics-engine-testbed-port-to-monogame-3-6/9113)'. So get creating!