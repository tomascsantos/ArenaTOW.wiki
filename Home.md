![Logo](https://i.imgsafe.org/0b6bb46a4c.png)
# Welcome to the ArenaTOW Wiki
ArenaTOW is an add-on to the popular [BattleArena](http://wiki.battleplugins.org/Main_Page) plugin. This plugin adds a MOBA game mode similar to League Of Legends. The basic premise of the game is as follows: two teams of about 3 players face off in an arena. The objective is to destroy the enemy's Nexus before yours is destroyed. Friendly and Enemy Towers are located around the map to protect the Nexus. Both teams periodically spawn minions that pathfind their way to the enemy nexus.    


## Features Include
#### - Nexus (Elder Guardian): 
Each Arena must have two Nexi, (Red and Blue for the respective teams). When either nexus is destroyed the game is finished. The nexus has a powerful, long-range attack that targets enemy minions and enemy players.
#### - Tower (Golem):
Each arena can have multiple Towers for each team color. The stationary towers will target enemy players and Minions with fireball attacks in a 5x5 area.
#### - Minions (Zombies):
Minion spawn periodically and take a configurable path to the enemy nexus. The Minions wear colored hats that correspond to their team color. They will attack Minions, Towers, Nexus, and Players in that order. 
#### - No friendly fire
Entities on the same team don't hurt each other, including players.
#### - Extremely Configurable:
All Nexus, Tower, Minion Spawning and Player spawning locations are up to you! Minions take a path that is marked by you!   


## Planned Features

#### - Classes with Abilities
#### - Scoreboard showing Tower and Nexus Health
#### - In-Game Shop to upgrade weapon/armor/stats   

## Commands:
Note that all commands are prefixed with a customizable keyword that is by default "tow".
For example: "add Tower [Blue/Red] [Tower#] [Arena_Name]" really means "tow add Tower <Blue/Red> <Tower#> <Arena_Name>"
#### "Add" commands:
"add Tower <Blue/Red> <Tower#> <Arena_Name>"
"add spawner <Blue/Red> <Spawner#> <Arena_Name>"
"add deathroom <Blue/Red> <Arena_Name>"
"add Nexus <Blue/Red> <Arena_Name>"

#### "Remove" commands:
"remove Tower <Blue/Red> <Tower#> <Arena_Name>"
"remove spawner <Blue/Red> <Spawner#> <Arena_Name>"
"remove deathroom <Blue/Red> <Arena_Name>"
"remove Nexus <Blue/Red> <Arena_Name>"

#### "Clear" commands:
""