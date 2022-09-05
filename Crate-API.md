# WIP : page under construction. Tutorial is ready for use, but roughly drafted.    

## Maven  
Testing is on its way. this is a rough draft : 


add apple crates to your modding environement : (forge)  
```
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

dependencies{
    implementation fg.deobf("curse.maven:apple-crates-630726:{file id}")

}
```

note : {file id} replace this with the CF file id indentifier.   
example : 3828943  
from : https://www.curseforge.com/minecraft/mc-mods/apple-crates/files/3828943  
(sampled here is the 1.18.2-1.2.0 apple crates file)  

## Loading in a new crate  

best practice would be making a new class called CrateCompat  
in this class you can put a 'public void sattic init()' in which we will be calling the crate builder. 

making a crate is fairly easy. If your mod follows minecraft's standards of adding blocks, all you'd need to do is make a new crate builder  

```
import jackdaw.applecrates.api.AppleCrateAPI.AppleCrateBuilder;

public class CrateCompat(){
 public static void init(){
        new AppleCrateBuilder("myModId", "woodname").register();
 }
}
```  
this will pair up the 'woodname' to your modid. this will add a block to the game called 'applecrates:myModId_woodname_crate'  

Call CrateCompat.init() in your mod's constructor !!

```
@mod(modid)
public class mymod(){
   public mymod(){
       if (ModList.get().isLoaded("applecrates"))
            CrateCompat.init();
   }
}
```

do not forget to add dependency in your toml  
```
[[dependencies.mymodid]]
    modId="applecrates"
    mandatory=false
    versionRange="[1.2.0,)"
    ordering="NONE"
    side="BOTH"
```

you are now free to add a block model file to your mod, as well as a blockstate, item model, language entry, loot table, recipe , a non flammable tag and an axe harvest tag.  

too lazy ? no worries ! 

## Data Gen  
AppleCrates API exposes its datagen for you, so you dont have to manualyl try and figure out how AppleCrates does its thing.  

```
@Mod.EventBusSubscriber(modid = "myModId", bus = Mod.EventBusSubscriber.Bus.MOD)
public class DataGenerators {

    @SubscribeEvent
    public static void gatherData(GatherDataEvent event) {
        DataGenerator generator = event.getGenerator();

        if (event.includeServer()) {
            generator.addProvider(new CrateTag(generator, event.getExistingFileHelper()));
            generator.addProvider(new CrateRecipes(generator));
            generator.addProvider(new CrateLoot(generator));
        }
        if (event.includeClient()) {
            generator.addProvider(new CrateModels(generator, event.getExistingFileHelper()));
            generator.addProvider(new CrateStates(generator, event.getExistingFileHelper()));
            generator.addProvider(new CrateItems(generator, event.getExistingFileHelper()));
            //languages of choice here
            generator.addProvider(new CrateLanguage(generator, "en_uk"));
            generator.addProvider(new CrateLanguage(generator, "en_us"));

        }
    }
}
```

You do need the DataGen runs for this, so if you happen to have removed those, make sure to put them back in !  
running the data client will now generate all needed files for you.  
I believe you could also just make a new class extending this one, and annotating it with the event subscriber bus. [to be tested]  

## Datagen issues and Irregular Blocks  

if you happen to have an irregularity in your texture placement, do not worry.  

the crate builder can fix that problem up.  
CrateBuilder exposes a couple of methods for you to fix up pathing to your texture.  
#withSubFolder adds a subfolder to the basic path : 'modid/assets/textures/block/"subfolder"/texture.png'  
#withTextureName changes the name of the texture to pick. The mod defaults to the woodname you give it for registry (see _Loading in a new crate_ )  
#withSuffix changes the last part of the name of the texture. the mod defaults to woodname_planks when looking for a texture !  
#withParentFolder : f you goofed up somewhere, and your texture isn't located in 'block/', you can change that here. (popular directory is 'blocks')  

if your mod happens to have its textures in the minecraft namespace in lieu of your mod id's, you can use #textureInMinecraftDirectory  

All of these come with java doc. I suggest reading trough them if you think you need to use one of the above.  