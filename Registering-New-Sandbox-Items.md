# Register Items
To register items with Chaotic Workshop, create a new item which inherits from `ChaoticBaseSandboxEntity` and then tag it with the 
`vxRegisterAsSandboxEntityAttribute` 

```csharp
    /// <summary>
    /// The basic grey circle which is static
    /// </summary>
    [vxRegisterAsSandboxEntityAttribute("Grey Circle", TemplateModPack.ContactPackName, ModItemCategories.Circles, 0, 0, 68, 68)]
    public class TemplateItem_CircleGrey : TemplateBaseSandboxEntity
    {
        public TemplateItem_CircleGrey(vxGameplayScene2D level, Vector2 position)
            : base (level, position, true)
        {
            PhysicCollider = BodyFactory.CreateCircle(PhysicsSimulation,
                                                ConvertUnits.ToSimUnits(32),5,
                                                ConvertUnits.ToSimUnits(Position));


            PhysicCollider.Restitution = 0.25f;

            this.PhysicCollider.IsStatic = true;
		}

        public override void Update(GameTime gameTime)
        {
            base.Update(gameTime);

            // TODO: Add update logic here!
        }
    }
```

## Attributes
The `vxRegisterAsSandboxEntityAttribute` allows your new entity type to be automatically registered with Chaotic Workshop with the game. There's some information you need to provide though:

```csharp
[vxRegisterAsSandboxEntityAttribute(name, category, subcategory, iconX, iconY, iconWidth, iconHeight)]
```

### Name
first the *Name*, followed by the *Main Category*. 

### Category
It's recommended that you use the `Content Pack Name` here so that all the entities for your content pack are kept together. You don't need to though, for instance if you want to add an item to the existing Categories, you can here!

### Sub Category
Next is the *Sub Category* This helps break up items into finer groups based off of what they do and how they react!

### Sprite Sheet Location
The location in the sprite sheet for this Entity is entered here. This is what the engine will default too when it draws your entity.

# Regsiter Sub Categories
You'll also need to register the sub categories. You can do this in the `Initialise(...)` method in the content pack class. You register by calling the following

```csharp
RegisterNewCategory("Template Mod!", ModItemCategories.Circles, Rectangle.Empty, Color.MonoGameOrange);
```