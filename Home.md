> Minecraft Wiki of Code

Many people enjoy mods, plugins and datapacks where you can get custom models with custom abilities when you right-click with the item.

To do this, you can make a datapack which you need to imput these commands to put in you .mcfuntion file or you can simply imput these in a command block

Generating the Custom Item in Game You might want to make a custom item on mcstacker.net. Make sure to make a custom Custom Model Data and Custom Tag!

> Custom Abilities

Command 1 - Imput this command into a repeat command (make sure always active is activated on this command block)

/scoreboard objectives add SCOREBOARD minecraft.used:minecraft.carrot_on_a_stick For this command, we will use a carrot on a stick as our right-click detector. This scoreboard starts off your custom abilities of your custom item (in my case a wand)

Command 2 - the custom abilities (Put this in a connecting Chain command block of the previous command)

/execute as @a[scores={SCOREBOARD=1..},nbt={SelectedItem:{id:"minecraft:carrot_on_a_stick",tag:{TAG:1b}}}]

This command will start off your custom abilities. If you want it to summon lightning say after the code above: run at @s anchored eyes run summon minecraft:lightning_bolt ^ ^-1 ^5

Command 3 - Resetting your Scoreboard (Unlimited custom ability) This will also be set in a connecting chain command block of the previous command.

/scoreboard players set @a[scores={SCOREBOARD=1..}] SCOREBOARD 0

> Custom Model Data Generating the Custom Item

Many different servers have custom items with non vanilla models and textures. This is where the Custom Model Data comes in. Before you start making your custom item, generate it in mcstacker.net. Make sure to create a Custom Model Data (123456) and Custom Tag (:1b). Feel free to make it as overpowered as you want. Your imagination is the Limitation.

Model Making (Making the json file)

You can create the model through blockbench (url: blockbench.net). Make the model and create you custom textures or import them. Then name your file 1.json. Open the 1.json file and edit the pathway of the textures. Make sure that you make a path way in your texture pack folder with item/custom_textures/and your images more information can be found on this url:https://www.youtube.com/watch?v=4DiwHcW48Qg&list=PLWcTmOXxSSbcbHA1EvMDnTqiutUbeI335&index=4&t=356s

> Import into your Minecraft Game

So you will havw to import your custom item through a resource pack. The steps will be in the video above. When you do that type in the command in chat or generate a mcstacker item into a command block. Chat: /give minecraft:(item){CustomModelData=(generated custom model data (1))}

There will be your custom item! Enjoy! This will reset your scoreboard so that you can continuosly use your custom ability!
