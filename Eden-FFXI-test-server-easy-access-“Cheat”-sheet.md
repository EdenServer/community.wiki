_Many thanks to Steam & Lilswitche for the original guide._

# Table of contents

### [Connecting to the test server](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-“Cheat”-sheet#connecting-1)
### [GM commands](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-“Cheat”-sheet#gm-commands-1)
1. [Getting started](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-“Cheat”-sheet#1-getting-started)
2. [The basics](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-%E2%80%9CCheat%E2%80%9D-sheet#2-the-basics)
3. [Adding items/key items](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-%E2%80%9CCheat%E2%80%9D-sheet#3-adding-itemskey-items)
4. [Adding currencies](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-%E2%80%9CCheat%E2%80%9D-sheet#4-adding-currencies)
5. [Notorious monsters](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-%E2%80%9CCheat%E2%80%9D-sheet#5-notorious-monsters)
6. [Quests, missions and nation rank](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-%E2%80%9CCheat%E2%80%9D-sheet#6-quests-missions-and-nation-rank)
7. [Crafting](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-%E2%80%9CCheat%E2%80%9D-sheet#7-crafting)
8. [Dynamis](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-%E2%80%9CCheat%E2%80%9D-sheet#8-dynamis)
9. [Assault](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-%E2%80%9CCheat%E2%80%9D-sheet#9-assault)
10. [Setting or checking mods/Adding buffs](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-%E2%80%9CCheat%E2%80%9D-sheet#10-setting-or-checking-modsadding-buffs)
11. [Forcing mobs to use specific skills/magic](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-%E2%80%9CCheat%E2%80%9D-sheet#11-forcing-mobs-to-use-a-specific-skillmagic)
### [Other](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-“Cheat”-sheet#other-1)
12. [Problems getting on test server](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-“Cheat”-sheet#12-problems-getting-on-test-server)
13. [Links to all DSP IDs](https://github.com/EdenServer/community/wiki/Eden-FFXI-test-server-easy-access-“Cheat”-sheet#13-links-to-all-dsp-ids)

## Connecting

1. Create a new Ashita config for testing only. Set the server to “play.nodgio.com”.
2. Connect to the server and create a character. When loggingg in you’ll see “downloading data” and it won’t finish loading. This is normal. See the link on authorizing your computer.
3. Authorize your computer to access the test server. [Instructions](https://github.com/EdenServer/testserver-auth)

## GM COMMANDS

### 1. Getting started

_When logging on for the first time here are some helpful commands to get you started. Simply type into your chat box the following:_

| Utility | Command | Notes |
|-- |-- |-- |
| To get ALL spells | `!addallspells` | |
| To cap ALL skills (magic/combat) | `!capallskills` | |
| To add ALL automaton attachments | `!addallattachments` | |
| To add merits | `!setmerits 30` | |
| To add ALL maps | `!addallmaps` | |
| To get max inventory, add wardrobes, add all spells and skills | `!playtest yourcharname RDM` | Enter the job of your choice with the 3 letter abbreviation, this will also fill your inventory with a predetermined set of gear for that job, useful for quickly swapping to any job you have not already added gear for. |

***

### 2. The Basics
| Utility | Command | Notes |
|-- |-- |-- |
| Make yourself a GM | `!togglegm` | What this command does is removes all player/npc collision (you can run through players/npc/mobs), it also makes it so you do not get aggro |
| Quickly move to any zone | `!zone` (auto translate name for zone) | |
| If you want to travel to specific coordinates in current zone | `!pos x y z` | |
| Change your movement speed | `!speed` ## | (Enter a number between 40-255, 40 is normal Eden movement speed, 255 is the max speed possible) |
| Change your job/subjob | Main job: `!changejob JOB ###`<br />Sub job: `!changesjob JOB ###` | (JOB is the 3 letter abbreviation, the ## is the level you want) Example: `!changejob SAM 75` and then `!changesjob WAR 37` would make you 75SAM/37WAR |
| To instantly kill a mob| `!kill` | Note: If used before engaging, you will not receive any exp/loot |
| Make yourself/a mob immortal | `!immortal` | (If targeting a mob, the mob will become immortal, useful if you want to test something but not kill the mob) |
| Godmode | `!godmode` | (Type a second time to remove)<br />This command gives you the following permanent buffs:<br />-Massive HP/MP/TP regen<br />-Chainspell<br />-Hundred fists<br />-Massive MAB, attack, evasion, defense and magic defense<br />-Massive resistance to all damage/spells/debuffs<br />-A few other buffs<br /> |
| If you want `!godmode` but want to deal and take normal damage | `!regen` | This will give you hp/mp/tp regen, chainspell, hundred fists, but the damage you do/damage you take/your resistance to debuffs  are not buffed. |
| To find the ID of an NM or NPC | `!search name` | The name is not case sensitive and doesn't need to be fully typed in, for example you could type !search cerb to find the ID for Cerberus, however typing out the full name will reduce the results shown after you enter the command. You must be in the same zone as the NPC/NM you’re using !search on.
| To instantly travel to any player or NPC/MOB ID | `!gotoid #######`<br />!goto “Player name” | |
| To reset ALL abilities | `!reset` | This will instantly reset all current cooldowns |
| To give yourself or a mob TP/HP/MP | `!tp 3000`, `!hp 1000`, `!mp 1000` or any number you want WHILE TARGETING YOURSELF | For giving a monster TP or reducing or raising its HP/MP, you must type the actual word “target” while targeting the mob. `!tp target 3000`, `!hp target 5000`, `!mp target 5000` |
| To get a TARGETED NPC/Mobs ID# | `!getid` | Useful if you happen to find a bugged mob or anything like that so it can be easily identified |
| Checking a mob’s stats | `!statcheck` while targeting it | Used to see ALL of the mob’s stats, HP/MP, current TP, acc/att/def/mdef, attributes, magic resistances. This is useful for many things, one of which is checking the mob’s job/subjob. Jobs will be represented with a number, to know which number is which job simply look at the status > jobs and start at the top going left to right then down, WAR is 1, PUP is 18. Disclaimer: Using !statcheck should not be used for personal benefit, it is strictly to be used for appropriate testing related purposes. |
| Move through walls | `!wallhack` | This will remove collision with ALL obstacles/terrain. Enter command a second time to disable |
| Debug mode (lets you enter any battlefield fight without prerequisites | `!debugmode` | This is useful for testing BCNM/KSNM/ISNM/Quest/Mission fights at different battlefield entrances without having to have the required quest/mission progress or item like cloud evoker, BCNM orbs, etc. |

***

### 3. Adding Items/Key Items
<ins>Adding any item:</ins>

!additem NAME_OF_ITEM qty

Or

!additem ###### qty

You can either type the name of the item in all caps with an underscore in between each word or you can enter the item’s ID number. Follow the name or ID with the quantity if the item is stackable, entering a quantity for something not stackable will result in an error. Examples:

!additem SHIHEI 99 will give you 99 Shihei

!additem PEACOCK_CHARM will give you a peacock charm

+1s are represented by HQ, i.e. BEHEMOTH_RING_HQ

NOTE: for some items the name of the item in your inventory will not suffice. Example:
!additem ECHO_DROPS 12 will not work. You need to hover over the item and type the entire thing out:

!additem FLASK_OF_ECHO_DROPS 12 is what you would need to type.

For any item you are having issues adding by typing it’s name, simply look up the item on FFXIAH.com and the web address will have the ID number. For echo drops the ID is 4151 so !additem 4151

<ins> Adding key items:</ins><br/>
!addkeyitem FULL_NAME_OF_KEY_ITEM
Self explanatory. You’ll use this for a bunch of things, like quests/missions/giving yourself all the items to enter dreamlands/northlands dynamis, etc.

It may  be necessary for some testing to delete a key item (so you can obtain it again)
!delkeyitem FULL_NAME_OF_KEY_ITEM
Or
!addkeyitem ## (If you happen to have the ID number for the KI)

A full list of all key items in FFXI can be found here with their properly spelled name and ID number:
http://wiki.dspt.info/index.php/Key_Item_IDs

<ins>Adding temp items:</ins><br/>
!addtempitem FULL_NAME_OF_TEMP_ITEM qty
Or
!addtempitem ###### qty

***

### 4. Adding Currencies

Gil:

!setgil ######## (or !additem 65535 value)

If using !setgil, you will not get a system message about the added gil but it will show in your equipment screen

All other "currency" types:

!addcurrency CURRENCY_NAME qty

What this includes is currencies such as, assault points, imperial standing, conquest points, guild points, Zeni and Ballista points, here is the proper syntax for each of them:

Conquest Points/Imperial Standing:

sandoria_cp

windurst_cp

bastok_cp

imperial_standing

Guild Points:

guild_fishing

guild_cooking

guild_alchemy

guild_smithing

guild_leathercraft

guild_bonecraft

guild_weaving

guild_goldsmithing

guild_woodworking

Assault points:

leujaoam_assault_point

mamool_assault_point

lebros_assault_point

periqia_assault_point

ilrusi_assault_point

nyzul_isle_assault_point

Zeni/Therion Ichor/Ballista:

zeni_point

therion_ichor

Ballista_point

***

### 5. Notorious Monsters

Finding the ID of the NM you want to pop:

!search name

As stated in "The Basics" this is not case sensitive nor does it need to be the full name. YOU MUST BE IN THE SAME ZONE AS THE NM YOU ARE USING !search ON.

![unnamed-5](https://user-images.githubusercontent.com/6099499/232308412-f43ad07d-e538-4715-9d93-f22e00bbc347.png)

Cerberus's ID is 17027458

Getting to the NM:

!gotoid ######## 

If the NM is currently spawned, you will instantly be transported to it!

![unnamed-4](https://user-images.githubusercontent.com/6099499/232308413-ad2d7e19-f5d1-4694-84c5-628e148e88f2.png)

If the mob is not up, you will still be transported, but to its last known location if it has been spawned since the last test restart. Otherwise you can !spawnmob ####### and then !gotoid #######

![unnamed-3](https://user-images.githubusercontent.com/6099499/232308414-93a1d3f4-48a6-45d8-9931-987bce4a3c45.png)

Spawning/despawning an NM:

!spawnmob #######

![unnamed-2](https://user-images.githubusercontent.com/6099499/232308381-8e54aa10-345d-4081-998d-bd7d69b5c315.png)

If for some reason you want to despawn the mob (avoiding quest counters, faster respawn) simply do:

!despawnmob ######## 

![unnamed](https://user-images.githubusercontent.com/6099499/232308350-0a0bc970-2a0c-4ab1-b638-7665c90d094f.png)

***

### 6. Quests, Missions and Nation Rank

Setting your nation rank:

!setrank yourplayername NATION ranknumber

An example: !setrank Cheatmeal WINDURST 10

Adding a mission or quest to your log:

!addmission MISSION_AREA MISSION_NAME

!addquest QUEST_AREA QUEST_NAME

If a quest (or mission) is in Windurst, you would type:

!addquest WINDURST MISSION_NAME

For the quest "Onion Rings" in windurst you would type:

!addquest WINDURST ONION_RINGS

You can also type in the area ID instead of the name.

!addquest 2 ONION_RINGS

Here is a list of the mission and quest area IDs, respectively.
**Mission**

![image](https://user-images.githubusercontent.com/6099499/232181350-6895c0e2-a123-4980-bd1e-b4b1b8839ec2.png)

**Quest**

![image](https://user-images.githubusercontent.com/6099499/232181355-947da2c4-bf1e-40d1-a229-3ff92e8066f0.png)

The following is a link to ALL mission and quest IDs

<http://wiki.dspt.info/index.php/Log_IDs>

Deleting a mission or quest:

Exact same format as above, except instead of !addquest or !addmission, you do:

!delquest

!delmission

Completing a mission or quest:

Exact same format as above, except instead of !addquest or !addmission, you do:

!completequest

!completemission

NOTE: some missions will reset upon zoning

Special mid-quest/mission testing commands:

!setplayervar yourplayername Quest[4][62]Prog ←- 

These variable names will be provided on the testing ticket and allow you to jump to certain points in the quest or mission. Useful for retesting certain points in the quest.

Remember: The mid quest/mission testing instructions will be posted on the ticket if applicable, so not much need to worry about this for general usage. If you want more information/to understand variables, KO wrote up a guide [here](https://github.com/EdenServer/testing/blob/main/resources/Variable_Tutorial.lua)

***

### 7. Crafting

Setting your desired crafting levels:

!setskill CRAFT level

An example: !setskill LEATHERCRAFT 70

The craft name must be all upper case, it is spelled exactly how it is shown in profile>crafting.

Note: Since you can set your skill to any number you want, you can ignore having to add +1 craft GP items and getting synthesis support.

!setcraftrank skill (i think you have to use the number) value allows you to give yourself higher ranks in a craft.

***

### 8. Dynamis

Getting started:

!additem TIMELESS_HOURGLASS

!zone [Auto translate the zone with the dynamis]

!search trail or !search heiro (Trail markings/ Heiroglyphs)

!gotoid ######## (the ID for the markings or glyphs)

Resetting Dynamis:

!resetdyna ## (The zone ID)

!resetdyna Playername

!resetdyna 135 would reset Xarcabard, for example

Note: Due to a weird bug, zone to a completely separate zone before doing the !resetdyna commands and make sure you have tossed your old hourglass(es).

The following is a list of all Dynamis zones and their respective zone ID:

![unnamed (3)](https://user-images.githubusercontent.com/6099499/232180475-e7a0f3b7-488a-4371-b26f-5b43589d31d5.png)

***

### 9. Assault

Entering the assault of your choice, quick and easy:

!assault #

Entering this will put you directly in front of the Runic Seal in the appropriate zone. It will also ready you for the assault so all you need to do is click the Runic Seal.

The following is a list of all the assaults (available and not available), their ID number and zone, all in order.

![unnamed (2)](https://user-images.githubusercontent.com/6099499/232180473-ebcae92d-3dd7-4594-89ea-f4a23d5fe49a.png)

***

### 10. Setting or checking mods/Adding buffs

Setting a mod on yourself or a mob:

!setmod MOD_NAME ##

Or

!setmod ID ##

Note: The ## is the percent for some mods, or an amount or other.

For example: !setmod DOUBLE_ATTACK 100 will set base double attack to 100% 

!setmod DOUBLE_ATTACK 50 will be 50%

![unnamed (5)](https://user-images.githubusercontent.com/6099499/232180477-c24a1436-e5a1-43ea-8604-c0a04ca1bf8f.png)

!setmod REGAIN 1500 will give 1500 TP per tick, !setmod REGAIN -1500 will take away 1500 TP per tick.

(You must target yourself or a mob, the command will affect whatever your target is)

!setmod has numerous applications to help testing. If you wanted to see what sort of melee damage an NM does but don't want it to cast any spells or use TP moves you could do: !setmod REFRESH -1000 to drain all of its MP and !setmod REGAIN -3000 so it never has TP. Then you could do !setmod QUAD_ATTACK 100 to make it quadruple attack 100% of the time.

Maybe you don't have !godmode on but are sick of getting petrified, you could target yourself and do !setmod EARTHRES 1000 to give yourself 1000 earth resistance.

![unnamed (4)](https://user-images.githubusercontent.com/6099499/232180476-0754213c-bb09-4e95-b64f-212ee1fd441e.png)

Perhaps you're trying to accurately simulate buffed DPS but dont want to create extra characters on the test server to bring out to buff yourself/haste yourself. You could do !setmod ATT ### to simulate a chaos roll, !setmod HASTE_MAGIC 35 to simulate marches+hastes. The possibilities are numerous.

Checking the "strength" of a mod:

!getmod MOD_NAME

Or

!getmod ID

Using !getmod will show you the exact strength of a mod. Maybe you think that a mob's double attack is too high? Multiple sources cite 10% DA but it seems much higher than that on the test server? !getmod 288 and you will give an exact number. Maybe a paralyze is too strong but wiki says that it should be very weak? !getmod 257 on yourself and it will show you how strong it is

![unnamed (1)](https://user-images.githubusercontent.com/6099499/232180472-7af41522-9369-43df-8de8-01a0f5b91bbf.png)

This shows a paralyze strength of 70%.

Giving yourself or removing a buff/status:

!addeffect STATUS_NAME

Or

!addeffect ID

(You must target yourself or a mob, the command will affect whatever your target is)

Alternatively, to remove a status:

!deleffect STATUS_NAME

Or

!deleffect ID

Note: You can NOT !deleffect on a mob, it can only be used on yourself.

This is useful for applying debuffs/buffs to mobs and/or yourself. It is also tremendously helpful to get rid of unwanted debuffs on yourself. !addeffect is only limited by the amount of statuses there are in the game.

A full list of all MODs and their IDs can be found here:

<http://wiki.dspt.info/index.php/Mod_IDs>

A full list of all STATUS EFFECTSs and their IDs can be found here:

<http://wiki.dspt.info/index.php/Status_Effect_IDs>

***

### 11. Forcing mobs to use a specific skill/magic

Forcing a mob to use a specific TP move:

!mobskill ### (!mobskill 395 would be jet stream, for example)

Allows you to force a mob to use a specific skill. This is useful to test a skill itself, like when you want to confirm damage or shadow absorption. Skill numbers are available here

Forcing a mob to use a specific spell:

!mobspell ### (!mobspell 168 would be Thunder 4, for example)

Allows you to force a spell. Can only be used on spellcasting monsters, and can only force offensive spells as you'll be the target.

A full list of mob TP move IDs can be found here:

<http://wiki.dspt.info/index.php/Monster_Skill_IDs>

A full list of mob spell IDs can be found here:

<http://wiki.dspt.info/index.php/Spell_IDs>

## OTHER

### 12. Problems getting on test server
**I have never been on the test server:**
1. Open the command prompt. Search "Command Prompt" in the taskbar
2. Type in ipconfig /all and press Enter.

You need to find the “physical address/mac address”

![unnamed](https://user-images.githubusercontent.com/6099499/232180787-b85f41e0-7471-40da-b149-3773f056ee16.png)

There are multiple “physical address” on the screen so find the correct one.
This information will be used to grant you access to the test server on the PC/laptop with the respective address

**If you want to get access on another computer/device you need to do this again**

3. Make sure the address in your config file for launching eden shows the following:
--server play.nodgio.com

IT SHOULD NOT SHOW: --server play.edenxi.com (This is for live Eden)

4. The password and user name will be the SAME as your regular account.

NOTE:
If you change passwords for your main account later, the password to get on to test will be the same password you used when you got registered on the test server

### 13. Links to all DSP IDs

[Usable Item IDs](http://wiki.dspt.info/index.php/Usable_Item_IDs)

[Key Item IDs](http://wiki.dspt.info/index.php/Key_Item_IDs)

[Mod IDs](http://wiki.dspt.info/index.php/Mod_IDs)

[Monster Skill IDs](http://wiki.dspt.info/index.php/Monster_Skill_IDs)

[Status Effect IDs](http://wiki.dspt.info/index.php/Status_Effect_IDs)

[Spell IDs](http://wiki.dspt.info/index.php/Spell_IDs)

[Log IDs](http://wiki.dspt.info/index.php/Log_IDs) (Quest/mission name IDs)

For fun: [Costume IDs](http://wiki.dspt.info/index.php/Costume_IDs) (!costume ID##)