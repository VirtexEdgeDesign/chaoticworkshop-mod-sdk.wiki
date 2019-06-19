# Loading Content In Your Mod

Mods in Chaotic Workshop are organised into Mod Packs classes. Each mod must have a class which inherits from `ChaoticModPack` class. In the sample, the Mod Pack class is the [TemplateModPack](https://github.com/VirtexEdgeDesign/chaoticworkshop-modkit/blob/master/ChaoticWorkshopModKit/TestBedModPack.cs) class.

```csharp
public class TemplateModPack : ChaoticModPack
{
     //...
}
```
# Content

## Load Content Packs Sprite Sheet
By default, each sandbox item uses it's Mod Pack's sprite sheet to draw from. In the Mod Pack class, you need to override the method `LoadSpriteSheet()` to load the appropriate texture.

```csharp
/// <summary>
/// Load your sprite sheet here
/// </summary>
/// <returns></returns>
protected override Texture2D LoadSpriteSheet()
{
    return Content.Load<Texture2D>("textures/spritesheet");
}
```

## Loading Other Content
For loading other content which is used by your mod, you can override the following functions to load the appropriate content:
```csharp
protected override void LoadSoundEffects()
{
    // load sound effects here

    // example code:
    // vxSoundEffectManager.LoadSoundEffect(Content, key, "path/to/soundeffect");
}
protected override void LoadMusic()
{
    // load music here

    // example code:
    // ChaoticCore.Music.Songs.Add(new vxSong(Content.Load<Song>("path/to/music"), "enter title", "author"));
}
protected override void LoadTextures()
{
    // load textures here

    // example code:
    // myTexture = Content.Load<Texture2D>("path/to/texture");
}
```

Now that we have our content loaded, we can now create some sandbox entities to use the content!

