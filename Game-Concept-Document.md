## Game Concept Document

### Working title

* 100 days to salvation

### Concept statement

* Your fortress is under siege from maleficent forces. Harness resources and magic, building defenses to survive 100 days until salvation can arrive. 

### Genre(s)

* Tower Defense

### Target audience

* This game is designed to be played like an old flash game. This places our target audience as ages 10+.

### Unique Selling Points

* In 100 Days to Salvation, you don’t have levels or progress tracking. You must survive 100 waves of enemy attacks using your resources wisely to build a solid defense. Upon failing you can hone your strategy and learn that every choice from day 1 will impact your odds of surviving 100 days. Towers can be upgraded in different ways with 1 specialization, and one secondary skill. This prevents players’ towers from being too overpowered, but also allows for different synergies. Players will also be able to upgrade their fortress at the expense of not upgrading towers.

### Player Experience and Game POV

* The player is the commander of the fortress. The commander is left nameless and genderless to allow the player to put themselves in the position regardless of age or gender. The player is supposed to feel suspense during their play, weighing strategical options when using limited resources. This builds pride when their actions and choices lead to survival. Increasing difficulty gradually but continually keeps the player always just on or behind the power curve. Players can upgrade towers during the wave, but the fortress only between waves.

### Visual and Audio Style

* The game will take an animated visual style. Visually the game should come across as lighter/fun and less serious. This will help engage more types of players by not making the concept of the game overly serious and make it more appealing to a younger audience.  The game will be played from a side view of the battlefield, allowing players to see every available tile and all enemies at once. 
 
### Game World Fiction

* The world is set in a battle between humans and monsters. The monsters want world domination to enslave humanity to make pizza for their evil pizza parties.

### Monetization

* Currently there is no monetization factor, however future expansion might have nonintrusive adds. 

### Platform(s), Technology, and Scope (brief)

* This initially being developed to be played in a PC web browser. This is being developed by a team of 1 to 2 developers using Unity and C#. Expected development time is 3 months for a playable demo. Longer for full art asset and animation integration. This project is a learning experience and many setbacks are expected. There are no projected risks at this time as this is a passion project, and not a monetized project.

### Core Loops

* There is a soft form of levels. Each level takes place during 1 day. The say will start at sunrise and enemies from the wave will spawn in a random lane. Players will then start building towers to defend against the monsters. Players will passively generate magic fairies that will be used to build and upgrade towers.  At the end of the day when the sun sets, players will get to spend all remaining fairies on upgrading their fortress. Future monetization could allow for double resource modes, or banner ads in some menus.

### Objectives and Progression

* The player will start at the main menu with options for regular play or a tutorial. The tutorial will explain to the player how the enemies attack, how to place defenses and how to collect resources. The main game will start on day one with a small intro cutscene. Then the gameplay loop starts and the player goes through the day to day loop, only being interrupted by short cutscenes to introduce new enemy types. Once the player clears day 100 the end cutscene will play and the game will end. The players short term goal is to kill all the enemies in a wave attacking their fortress, with the long term goal to survive all 100 days. The looping of the gameplay cycle allows the player to really feel the fatigue of war and a siege of 100 days. The players victory at the end provides them the glory of not only winning, but as saving their people.

### Game Systems

* Menu systems will provide interaction to select game mode or settings. Menus will also allow the player to upgrade the fortress in between rounds, and a small side menu will allow the upgrade of towers during the round. 

* Towers will come in 3 types, resource generation, attack, defense. When monsters attack towers the tower will take damage and eventually be destroyed. 

* Defense towers are there to stall or block enemies, attack towers deal damage to the enemies, and resource generation towers allow players to get more fairies.

*Projectile systems will store projectile specific information such as damage, type and speed.

* Wave managers will need to store the number of enemies for each wave for all 100 waves. They will be responsible for tracking when to spawn enemies and which enemies to spawn. Spawners will have a random spawn rate to ebb and flow the pace of combat. If extra development time is found, there will be a second wave manager that is percentage based to dynamically create and spawn infinite waves of enemies. These percentages will change as the player survives longer.  

* Resource management systems will be required for spawning passive income, but also for collecting resources from towers. This will also be needed for deducting resources from the players pool for upgrade payments. 

* Towers will need logic to detect and attack enemies in their range. 

* Damage systems will be needed to apply a set amount of damage to a specified targets health component. 

* Enemies and towers will need health components.

* A game state manager will be used to determine when the player is in the day, in the upgrade period between waves, or in the pause menu. 

* A tower placement system will be needed to allow the player to drag and drop towers onto the battlefield.

* The player will mostly interact with the tower placement system, and the menu system. The other systems are all required for the simulation to run and behave in the desired way.

### Interactivity

* The player takes a view over the entire battlefield, allowing a gods-eye view and management. The player’s UI overlay gives access to new towers for the player to drag and drop onto the battlefield. When a tower is selected, that menu will swap to show available tower upgrades. Physics and combat is all simulated by the game and not influenced directly by player input.
