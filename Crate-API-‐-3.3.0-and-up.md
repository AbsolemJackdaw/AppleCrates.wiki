## Maven  

Add apple crates to your modding environement   
  
```gradle
repositories {
    mavenLocal()
    maven {
        name = 'Curse Maven'
        url = 'https://cursemaven.com'
        content {
            includeGroup 'curse.maven'
        }
    }
}
```  

Add your (mod)implementation
### Neo/Forge
```gradle
dependencies{
    implementation ("curse.maven:apple-crates-630726:{file id}")
}
```
### Fabric
```gradle
dependencies{
    modImplementation ("curse.maven:apple-crates-630726:{file id}")
}
```

note : {file id} replace this with the CF file id indentifier.   
example : 7035771  
from : https://www.curseforge.com/minecraft/mc-mods/apple-crates/files/7035771  
(sampled here is the Apple Crates-fabric-1.21.1-4.0.1)  

## Loading in a new crate  

The best practice would be making a new class called CrateCompat  
In this class you can put a 'public void static init()' in which we will be calling the crate builder. 

Construct a new Builder for each crate you want to add.  
This will pair up the 'woodname' to your modid. this will add a block to the game called 'applecrates:myModId_woodname_crate'  

_**Best practice tip** : The woodname should match the registryname of the wood or planks you want to add a crate for._  

```java
import jackdaw.applecrates.api.AppleCrateAPI.AppleCrateBuilder;

public class CrateCompat(){
    public static void init(){
        new AppleCrateBuilder("myModId", "woodname").register();
    }
}
```  

Call CrateCompat.init() in your mod's constructor !!

### Neo/Forge
```java
@Mod(MyMod.MODID)
public class MyMod{
      public static final String MODID = "mymod";
      public MyMod(){
         CrateCompat.init();
      }
}
```   

Do not forget to add dependency in your toml:  

* Hard dependency for an addon or compat layer mod  
```toml
[[dependencies.mymodid]]
    modId="applecrates"
    type="required" #mandatory = true
    versionRange="[3.3,)"
    ordering="NONE"
    side="BOTH"
```  
* Soft dependency for an integrated compat layer:  
```toml
[[dependencies.mymodid]]
    modId="applecrates"
    type="optional" #mandatory = false
    versionRange="[3.3,)"
    ordering="NONE"
    side="BOTH"
``` 
### Fabric

```java
public class MyMod implements ModInitializer {
      @Override
      public onInitialize(){
         CrateCompat.init();
      }
}
```  

## Register the crates to your Modloader  
After having build your own crates, you will need to register them to the modloader's Registries so the game knows your items exist.  
For Neo/Forge you will have to provide your own block, item and block entity registry.  
To register your crate to the registries, call ```java GeneralRegistry.prepareForRegistry```
### Neo/Forge  
```java
    public static final String MODID = "mymod";
    public static final DeferredRegister<Block> BLOCKS = DeferredRegister.create(ForgeRegistries.BLOCKS, MODID);
    public static final DeferredRegister<Item> ITEMS = DeferredRegister.create(ForgeRegistries.ITEMS, MODID);
    public static final DeferredRegister<BlockEntityType<?>> BLOCK_ENTITY_TYPES = DeferredRegister.create(ForgeRegistries.BLOCK_ENTITY_TYPES, MODID);

    public MyMod() {
        BLOCKS.register(bus);
        ITEMS.register(bus);
        BLOCK_ENTITY_TYPES.register(bus);

        new AppleCrateAPI.AppleCrateBuilder("compatModId", MODID, "woodname").register();

        GeneralRegistry.prepareForRegistry(MODID, BLOCKS, ITEMS, BLOCK_ENTITY_TYPES);
    }
```  

### Fabric  
```java
    public static final String MODID = "mymod";

    @Override
    public void onInitialize() {

        new AppleCrateAPI.AppleCrateBuilder("compatModId, MODID, "woodname").register();

        GeneralRegistry.prepareForRegistry(MODID);
    }
```  

## Finalizing your addon  
You are now free to add a block model file to your mod, as well as a blockstate, item model, language entry, loot table, recipe , a non flammable tag and an axe harvest tag.  

too lazy ? no worries ! 

## Data Gen in Neo/Forge  
Apple Crates API exposes its datagen for you, so you dont have to manually try and figure out how Apple Crates does its thing.  

```java
@EventBusSubscriber(modid = "myModId")
public class DataGenerators {
    @SubscribeEvent
    public static void gen(GatherDataEvent event) {
        DataGenerators.generatedCrates("myModId", event);
    }
}
```

If you are making a compat layer for a different kind of mod, and you want to use Applecrates' Neo/Forge's provided datagen runs, you are going to want to edit your Builder's constructor.  
A compat mod ID is asked. This has to be the same as the mod's id you are making an addon for. The builder will then look for the textures in the mod's namespace. 

```java
new AppleCrateBuilder("compatModId", "myModId", "woodname").register();
```  
example: 

```java
new AppleCrateBuilder("biomeswevegone", "bwg_crates", "woodname").register();
```  

## Datagen issues and Irregular Blocks  

Applecrates' API looks for texture in default texture locations, which is "modid/block/texturename.png"
If you happen to have an irregularity in your texture placement, the AppleCrateBuilder has some methods you can use to patch up the pathing.   


* **withSubFolder(string subfolderName) **  
        Looks for the texture in the provided subfolder  : 'modid/assets/textures/block/"subfolder"/texture.png'  
* **withTextureName(string texturename)**   
        Changes the name of the texture the builder looks for. The default name it looks for is the same as the woodname you pass as an argument in the builder's constructor (see _Loading in a new crate_ ). Note that the builder appends "_planks" to look for a  'woodname_planks' texture.  
* **withSuffix(string replacementSuffix)**  
        Changes aforementioned '_planks' part of the name of the texture. You provide a replacement for the entire default suffix '_planks'.  
* **withParentFolder(string folderName)**   
        Changes the parent directory to the provided folderName. Useful if your texture isn't located in the commonly used 'block/' folder. Mostly because a popular folder name is 'blocks'  
* **withBlock(String blockRegistryName)**  
        Looks up a block in the block registry and uses all of its texture properties. Best used as a last resort if the wood you are making a crate for wildly differs from conventions and previous methods cannot fix your texture issues.  
* **textureInMinecraftDirectory()**
        Looks for the block or plank texture in the minecraft directory, rather then the modID's directory. This method was added for mods that have innate Optifine compatibility, which requires textures to be in the minecraft directory. very optional. evade if possible.  

# Integrating Applecrates natively in your own mod  
The entire previous guide was mostly written to make a seperate mod as an addon and compat layer to applecrates and the mod of your choosing.  
If you wish to directly integrate Applecrates in your mod as innate support, follow these extra steps:   

### Aforementioned best practice  
Make sure all applecrates reference and imports are located in one class only.  
Move all your code to a class called i.e. : CrateCompat.  
To prevent the class from loading when applecrates is not installed, check if the mod is loaded. If its not loaded, do not execute the init() method or any code from the class.  
  
Neo/Forge example  
```java
        if (ModList.get().isLoaded("applecrates")){
            CrateCompat.init();
        }
```

