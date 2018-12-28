# Getting Started Coding

Mods in Chaotic Workshop are organised into Content Packs. Each mod must have a class which inherits from `ChaoticModPack` class. 

```csharp
public class TemplateModPack : ChaoticModPack
{
     //...
}
```

## Register Items
To register items with Chaotic Workshop, override the `OnRegisterSandboxItems()` method. A sample is shown below:

```csharp
/// <summary>
/// Register your Items here.
/// </summary>
protected override void OnRegisterSandboxItems()
{
    base.OnRegisterSandboxItems();

    // Register a New Category
    RegisterNewCategory("Template Mod!", TemplateEntityCategories.TestBed_CirclularItems, Rectangle.Empty, Color.MonoGameOrange);

    // Register new items here
    RegisterNewItem(typeof(TemplateItem_CircleGrey), "Grey Ball", TemplateEntityCategories.TestBed_CirclularItems, new Rectangle(0, 0, 68, 68));
    RegisterNewItem(typeof(TemplateItem_CircleGreen), "Green Ball", TemplateEntityCategories.TestBed_CirclularItems, new Rectangle(68, 0, 68, 68));
    RegisterNewItem(typeof(TemplateItem_CircleOrange), "Orange Ball", TemplateEntityCategories.TestBed_CirclularItems, new Rectangle(68 * 2, 0, 68, 68));
    RegisterNewItem(typeof(TemplateItem_CirclePurple), "Orange Ball", TemplateEntityCategories.TestBed_CirclularItems, new Rectangle(68 * 3, 0, 68, 68));
}
```