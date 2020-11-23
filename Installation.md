The structures found in the compendium can be generated throughout your RWG world.

The following steps are a simple guide to get the compendium structures added to your world:
1. Download the compendium and ensure the .rwgfast files are saved to the **YOURSERVER/plugins/RealisiticWorldGenerator/Structures** folder.  
2. Browse to **YOURSERVER/plugins/RealisiticWorldGenerator/worlds/YOUR_RWG_WORLD** and open up the biomes.yml file in your preferred text editor (Notepad ++ recommended)  
3. Locate the biome(s) you wish to add the structures to. As an example, we'll add the BT_CAMP structure to the jungle biome.  
![image](https://user-images.githubusercontent.com/71413112/99993302-7adaec00-2d85-11eb-9cb4-7f4e85cf4ce4.png)  
4. To add a structure to the chosen biome, find the _structures:_ text in the biome. Here, you will find some text, and then see _structures:_ again.  
![image](https://user-images.githubusercontent.com/71413112/99991379-f25b4c00-2d82-11eb-8efc-833c8dca76b5.png)  
5. Under the second _structures:_ text, you can add your desired structure by using the following format: - **STRUCTURENAME::WEIGHT**. If you look below, you can see that I've added the BT_CAMP structure so that it will spawn in the jungle biome, with a weight of 0.4.  
![image](https://user-images.githubusercontent.com/71413112/99991946-ad83e500-2d83-11eb-8e30-15aa90da3f96.png)  
6. Repeat steps 3-5 for each biome/structure you wish to add. Once you've added all your structures, I suggest copy + pasting the whole biomes.yml file into [this online YAML parser](https://yaml-online-parser.appspot.com/). It will tell you if there are any formatting errors that need to be fixed.  

For questions related to weights and the other options in biomes.yml, please visit [RWG's Wiki](https://confluence.syntaxphoenix.com/display/RWG/Biomes) for more information.  

You can find an example biomes.yml file [here](https://github.com/Waywardson22/Tavern-Compendium). Please only use this as a formatting aid. Do not copy + paste this over your world's biome.yml file.