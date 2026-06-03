All mods that are used in this pk3 file:

mefy extgametypes
weapon manager (added randomweaponpick + changed and added lines)
gasnade (weapon)
snowball
mapinfo
Text for server
getmapcvars
trapshooting
beachsoccer
teambash
countdown
Tug Of War
Tagteam
king of the hill
capture the toilet
control the crapper
rabbit
3rdp
snow
teambalance
server planes
spec eye
spawn protect
switchcfg
dominator
external_data
xmas tree
kick nade
squadmaker

** check server_example.cfg how to setup things with this mod **

** hud from 87-99 are taken! **

****************************************************************************************************************

=] Mefy extgametypes [=

Original mefy extgametypes
This mod is the heart of the whole mod because a lot of things run on the sv_extmaplist

Additional addons:

* Added the boxes for dm6 (stalingrad) [ UB_MOHaaMapMODv02 mod ]
* window bug for dm7 ( Meloen[BE] )
* mapfixes [ User_mapfix2_3 ]
* doorblocking
* added melt by grenade ==> activate by: set melt_nade "1"
* added icons on radar to show where objects (frozen body , flag,..) are ==> activate by: set mefy_radar "1"
	Activate both icons on radar for ctf and dem ==> activate by: set mefy_radar_both "1"
* meltpoint awards
* bot support (Bot will try to unfreeze in freeze-tag)
	files:
	ft
	spawn
	bot
	global/DMprecache.scr

---------------------------------------------------------------------------------------------------------------


=]weapon manager[=
**created by NHACOMAPAMAFU**
**edited by MeloenBe**
you can choose your weapons to play with
you can edit or add stuff in models/weapons/weaponsettings.scr
check colt45 for code

added randomweaponpick to randomly give a random weapon each new round

cvar:

randomweaponpick 0 or 1

wmode 0 (mod disabled)(wpistol and wnade disabled)
wmode 1 (mod enabled)(wpistol and wnade enabled)
wmode 2 (no weapon allowed)(wpistol 1, wnade 1)
wmode 3 (Only Sniper, Rifle, SMG and MG)(no bazooka, no shotgun)

wmode 10 (Only Sniper)(choice another weapon give you Sniper)
wmode 11 (Only Rifle)(choice another weapon give you Rifle)
wmode 12 (Only SMG)(choice another weapon give you SMG)
wmode 13 (Only MG)(choice another weapon give you MG)
wmode 14 (Only Bazooka)(choice another weapon give you Bazooka)
wmode 15 (Only 12)(choice another weapon give you 12)
wmode 16 (Only Sniper e Mauser)(choice another weapon give you Mauser)
wmode 17 (Only SMG and MG)(choice another weapon give you SMG)
wmode 18 (Only Sniper, Mauser, SMG and MG)(choice another weapon give you Mauser)
wmode 19 (Only Sniper, Rifle, SMG and MG)(choice another weapon give you Mauser)

wmode 20 (Only Springfield)(choice another weapon give you Springfield)
wmode 21 (Only KAR98sniper)(choice another weapon give you KAR98sniper)
wmode 22 (Only M1 Garand)(choice another weapon give you M1 Garand)
wmode 23 (Only Mauser)(choice another weapon give you Mauser)
wmode 24 (Only Thompson)(choice another weapon give you Thompson)
wmode 25 (Only MP40)(choice another weapon give you MP40)
wmode 26 (Only BAR)(choice another weapon give you BAR)
wmode 27 (Only STG44)(choice another weapon give you STG44)
wmode 28 (Only Allied Bazooka)(choice another weapon give you Allied Bazooka)
wmode 29 (Only Panzerschreck)(choice another weapon give you Panzerschreck)

wpistol 0 (pistol allowed-1ammo)
wpistol 1 (no pistol)
wpistol 2 (choice another weapon give you Colt 45-1ammo)
wpistol 3 (choice another weapon give you Walther P38-1ammo)
wpistol 4 (choice another weapon give you silencedpistol)
wpistol 5 (choice another weapon give you Bash gun)
wpistol 6 (choice another weapon give you normal gun)

wnade 0 (grenade allowed-1nade)
wnade 1 (no grenade)
wnade 2 (choice another weapon give you allies nade-1nade)
wnade 3 (choice another weapon give you Axis nade-1nade)
wnade 4 (gasnade 1 piece)
wnade 5 (gives 2 nades)
wnade 6 (gives rocks/snowballs)

Files:
global/opm_events.scr
global/weapontrade.scr
models/weapons/
models/projectiles/
models/fx/


---------------------------------------------------------------------------------------------------------------

=]gasnade[=

Files:
models/fx/Smoke_allied.tik
models/fx/Smoke_german.tik
models/projectiles/M2FGrenade_base.tik
models/projectiles/steilhandgranate_base.tik
Grenade/follow_projectile.scr
models/projectiles/nadesettingsallies.scr
models/projectiles/nadesettingsaxis.scr
---------------------------------------------------------------------------------------------------------------

=]snowball[=

Files:
models/fx/Snowball.tik
models/projectiles/nadeprimarysetting.scr
models/projectiles/nadesetting.scr
---------------------------------------------------------------------------------------------------------------


=]mapinfo[=

Shows the current map and next map on screen. If working with sv_extmaplist , then get also the gametypes.
Additionally, if you are working with the wmode for weapon, get the current weaponmode on screen
add extra maps or gametypes names in the settings map

cvars:
mapinfo (1 or 0) (default = 1)

important!
set the following into your server.cfg to make everything work perfectly

set nextmap ""
set g_mef_lastmap ""
set sv_maplist ""
set sv_extmaplist ""

File:
Global/libmef/gametypes.scr
Global/mapinfo.scr
Settings/gametypes.txt
Settings/mapnames.txt

---------------------------------------------------------------------------------------------------------------

=]Text for server[=

Text on the screen

File:
Global/infoscreen.scr

---------------------------------------------------------------------------------------------------------------

=]getmapcvars[=

Get all cvars for the playing map when working with the sv_extmaplist.
add all needed cvars in the mapcvars.txt at the correct map to load them.
This mod is called directly from the mefy extgametypes

File:
Global/libmef/gametypes.scr
Settings/mapcvars.txt

---------------------------------------------------------------------------------------------------------------

=]Trapshooting[=
**created by Ric-Hard**
Installs a trapshooting device in the map. You can also play trapshooting game (gametype 3)

Cvars:																|_/
 \_|	trapshooting 			   1 or 0	// Turns the mod on and off 					(default = 1)	|_/
 \_|	trapshooting_claytype 		clay or bomb	// Changes the claytype 					(default = clay)|_/
 \_|	trapshooting_broadcast_hit 	   1 or 0	// Player announces hits via chat				(default = 1)	|_/
 \_|	trapshooting_addkills 	   	   1 or 0	// get kill-points  (only in SH & BT)				(default = 1)	|_/
 \_|	trapshooting_teleport_player 	   1 or 0	// teleports the player to the trap if he is alone on the server(default = 1)	|_/
 \_|	g_extgametype			   ts // TrapShootingCompetition Stalingrad, requires Mefys Extended Gametypes mod1.2.2 or later|_/

Customizing:															|
 \_|	U can spawn your own traps into custom-maps or if u want to add extra traps to the stockmaps by					|_/
 \_|	adding a line of code in the mapscript before "level waittill spawn"								|_/
 \_|		Usage: exec global/trapshooting.scr ( origin ) ( angles ) an_unique_name 						|_/
 \_|																	|_/
 \_|		example: exec global/trapshooting.scr ( 1010 0 335 ) ( 0 0 0 ) homer4president

Files:
models/animate/adam-bombwall.tik
global/addkill.scr
global/DMprecache.scr
global/global_spawn.scr
global/spawnblock_mohdm6.scr
global/trapshooting.scr
global/libmef/gametypes/ts.scr

---------------------------------------------------------------------------------------------------------------

=]beachsoccer[=
**created by Ric-Hard**

play beahsoccer on obj/objteam3

cvar:
g_extgametype "beachsoccer"

Files:
global/spawnblock_obj_team3.scr
global/libmef/gametypes/beachsoccer.scr

---------------------------------------------------------------------------------------------------------------

=]teambash[=
**created by Ric-Hard & MeloenBe**

axis vs allies gun bashing game on dm/mohdm6 or obj/objteam3

cvar:
g_extgametype "teambash"

Files:
global/spawnblock_mohdm6.scr
global/libmef/gametypes/teambash.scr


---------------------------------------------------------------------------------------------------------------

=]countdown[=
**created by elgan**
**edited by MeloenBe**

This mod add's a radio to maps. Each team has
to find and keep the radio in their possession for the counter on the
oposite team to countdown. The player who finds the radio has the job of 
staying alive, if they die or leave the radio drops to the floor ready
to be found again. Once the countdown hits 0. The oposite team will explode.

The radio spawn points for the maps are held in script named after the maps in  the countdown folder.

The mod will choose between a random number of starting positions. 
I only added one but you can add as many as you want.
By adding them into an array of local.origin and then ending with the local.origin variable.
Each time you add an origin use the same format but increase the number by one for the index, for example.

main:

	local.origin[0] = ( 504 -5128 -447 )
	local.origin[1] = ( -1414 162 -127 )
	local.origin[2] = ( 120 96 9 )

end  local.origin

cvar:
countdown_hold_for	//Sets the time in seconds, That the player is allowed to hold the radio for.
			//If they are holding the radio for longer than this time, They will be forced to drop the radio.

countdown_death_print	//If set to 1, then it will print the location of the player when they die
countdown_time		//Sets the time for the mod to countdown from , default = 03:00
			//When changing this cvar. It must remain within 90:00. 5 characters long including ":"
countdown_light		//make the player with the radio glow (0=off or 1=on)
countdown_locate 	//Set default to 15. Each 15 seconds the place of the radio will be announced on supported maps into
			//the hud. If set 0 the location will not show. The location displays for 3 seconds and then fades out.
countdown_idle		//Set default to 300. When the radio is dropped or spawned after this amount of time in seconds the radio 
			//will respawn to another random location for that map. 




Files:
Countdown
HTR
global/spawnblock_mohdm6.scr
global/libmef/gametypes/countdown.scr

---------------------------------------------------------------------------------------------------------------

=]Tug Of War[=
** created by MeloenBE**

get a fixed total of more kills than the enemy

Files:
global/libmef/gametypes/tugofwar.scr
---------------------------------------------------------------------------------------------------------------

=]Tagteam[=
**invented by =|95th|=GenDonut , remade by MeloenBE and inserted into Freeze-Tag**

Similar to Freeze-Tag except that you can steal players from the other team

Files:
global/libmef/gametypes/tagteam.scr
global/libmef/ft.scr
global/libmef/hud.scr
global/libmef/respawn.scr
---------------------------------------------------------------------------------------------------------------

=]king of the hill[=
** created by Klownterfit**
**edited by MeloenBe**

control an area the get points

Files:
global/libmef/gametypes/koth.scr
---------------------------------------------------------------------------------------------------------------

=]capture the toilet[=
** created by jethro**
**edited by MeloenBe**

find and capture the toilet to get points

Files:
global/libmef/gametypes/ctt.scr
---------------------------------------------------------------------------------------------------------------

=]control the crapper[=
** created by Creaper**
**edited by MeloenBe**

control an area the get points

Files:
global/libmef/gametypes/ctt.scr
---------------------------------------------------------------------------------------------------------------

=]Rabbit[=
** created by Own3mall**
**edited by MeloenBe**

cvar:

set rpointskill 2 // Rabbit gets 2 points for each kill
set rkpoints 2 // The player who kills the rabbit gets this number of points
set rcolor green    // Sets glow color for rabbit Values [blue, green, red, purple, lgreen]
set rpoints 3 // Rabbit will receive this many points after a certain amount of time has passed that he has survived
set rtime 20 // how much time in seconds that a Rabbit needs to survive before given points.
set radarOn 1 // Turns the radar on.
set rTimeProtected 6 // Spawn protection for Rabbit.  Rabbit cannot be killed until 13 seconds have passed.
set rBrightness 250 // Brightness of Light on The Rabbit
set rDefenders 1 // Sets Rabbit Defenders
set rNumDefenders 3 // Allows 3 rabbit defenders
set ffaKillsCount 1 // 1= killing non-rabbit gives point ;  0 = no points
set rInformSurvivalPoints "1" // 1 = rabbit is informed when scoring points for surviving a specified number of seconds from the rtime cvar --- 0 = rabbit is not informed
set rRespawn "1" // 1 = Player respawns after becoming the rabbit --- 0 = Player does not respawn after becoming the rabbit
set rRealisticTime "0" // 1 = The time before a rabbit earns points varies on the number of players --- 0 = The time before a rabbit earns points does not vary by players // Minimum of rtime cvar or rTimeProtected + rNumPlayersB4Real + numberplayers / 2 
set rNumPlayersB4Real "8" // Before realistic time kicks in, this many players must be in the server
set rJumpMode "0" // Does the rabbit get to jump higher than other players?  1 = Yes 0 = No
set rJumpHeight "300" // How high should the rabbit be able to jump?  Default jump is 56 for all players --- higher number = higher jump
set rShowName "1" // 1 = Prints rabbit player's name :: 0 = Doesn't print
set rDebug "0" // Turns on/off debugging which is helpful for rabbit developer own3mall ---- 1 = on 0 = off


Files:
global/libmef/gametypes/rabbitffa.scr
global/libmef/gametypes/rabbittdm.scr
---------------------------------------------------------------------------------------------------------------

=]3rdp[=

cvar:
3rdp			1 or 0

Files:
global/3rdp.scr
global/DMprecache.scr


---------------------------------------------------------------------------------------------------------------

=]snow[=
**created by Ric-Hard**

Makes it snow

cvar:
sv_snow			1 or 0


Additional cvars that u can play around with to change the snowParameters on the fly:
cg_rain_speed
cg_rain_speed_vary
cg_rain_length
cg_rain_width
cg_rain_slant
cg_rain_min_dist
cg_rain_shader

Files:
global/snow.scr
global/DMprecache.scr

---------------------------------------------------------------------------------------------------------------

=]teambalance[=
**created by urm**

balancing the teams

cvar:
urm_tb			(Turns the Unrealmod Auto Team Balancer ON and OFF *1 = ON, 0 = OFF* [default=1])
urm_tb_uneven_display	(Displays the Teams UNEVEN! message, e.g: "Teams UNEVEN! [default=0])
urm_tb_teamshud		(Displays the amount of players on each team on the upper-right of the screen. [default=1])
urm_tb_teams_flasher	(This makes the title flash red when the teams are uneven."urm_tb_teamshud" must be "1" [default=1])
urm_tb_autobalance	(Activates auto balance of teams, automatically switches players to make the teams even [default=1])
urm_tb_dead_only	(Only switches dead players. Will cycle through the players until it finds a dead player [default=0])

File:
global/DMprecache.scr
mainframe/urm_teambalance.urm

---------------------------------------------------------------------------------------------------------------

=]flyable planes[=
**created by elgan**

adds flyable planes to the map

cvar:
planes (0 or 1 , default 0)
planes_use_teams (0 or 1 , default 0)

other settings inside server_planes

File:
global/DMprecache.scr
global/mike_torso.st
server_planes

---------------------------------------------------------------------------------------------------------------

=]Spec eye[=
** created by phils?**
**edited by Meloen[BE]**

spectating through the eyes of the one you are following

cvar:
spec_eye (0 or 1 , default 0)

File:
global/DMprecache.scr
global/spec_eye.scr
---------------------------------------------------------------------------------------------------------------


=]Spawn protect[=
**created by Meloen[BE]**

adds spawn protect

cvar:
spawn_protect (0 or 1 , default 0)
sv_invulnerabletime (set time, 0 is off)

File:
global/opm_events.scr
spawn_protect/spawn_protect.scr
---------------------------------------------------------------------------------------------------------------

=]Switchcfg[=
**created by Meloen[BE]**

adds a servermessage to announce a switch in configuration files when the server loads a different .cfg file

cvar:
switch xxx // xxx = your cfg file

File:
global/DMprecache.scr
global/switchcfg.scr
---------------------------------------------------------------------------------------------------------------

=]consolemessages[=
**created by Meloen[BE]**

adds consolemessages from the txt file to the server
Also adds a welcome message when a player joins the server


cvar:
consolemessages (0 or 1 , default 0)
consolemessages_waitTime (default 15)
consolemessages_initialstart (default 120)
consolewelcomemessage (0 or 1 , default 0)

File:
global/DMprecache.scr
global/opm_events.scr
global/consolemessages.scr
---------------------------------------------------------------------------------------------------------------

=]Dominator[=
**created by Meloen[BE]**

play Dominator FFA. The more kills you getn the harder it gets. Start with all weapns and gain less the more kills you get. Ending with bash kill

cvar:
g_extgametype "dominatorffa"

Files:
global/libmef/gametypes/dominatorffa.scr
models/weapons/weaponsettings.scr
---------------------------------------------------------------------------------------------------------------

=]external_data[=
**created by Meloen[BE]**

It will write, save and load data for the dominator mod into your openmohaa main.
It will show how many times you have fully won the game. Also adds a top 3 to show who won the most.

Files:
global/DMprecache.scr
global/external_data.scr
---------------------------------------------------------------------------------------------------------------

=]xmas_tree[=
**created by Sor , updated from elgan**

Add a xmas tree on the map

cvar:
xmas_tree (0 or 1 , default = 0)

Files:
xmas/xmas.scr
---------------------------------------------------------------------------------------------------------------

=]kick nade[=
**created by blackjack14**

kick a nade back to save your life

Files:
Grenade/Trigger.scr
models/projectiles/M2FGrenade.tik
models/projectiles/M2FGrenade_primary.tik
models/projectiles/steilhandgranate.tik
models/projectiles/steilhandgranate_primary.tik
---------------------------------------------------------------------------------------------------------------

=]squadmaker[=
**jv_map & Feho**

This mod allows players to be attached to one of the 3 or 4 squads per team.
A squad consists of 4 players, and each player can only be in one squad.
The first player to join a squad is the squad leader.
Each time a player is killed, he respawns near his squad leader.
When the squad leader dies, a new squad leader is chosen randomly from the players in the squad.

cvar:
squad  : to make the squadmaker work (0 or 1 , default = 0)
sqdmk_msgecho				:	Whether to echo server console (error) messages to all clients (default 0)
sqdmk_force_skins			:	Force all members of squad to use the same skin (and use officer skin for squad leader) (default 1)
sqdmk_show_command_level	: 	Shows command level to squad members (commanding, 2i/c, 3i/c etc) (default 0)
sqdmk_show_unit				:	Shows divisional unit of squad to squad members (default 1)
sqdmk_grenade_startammo		:	dmstartammo setting for grenades (set to 3 for ckr 1.1) (default 6)
sqdmk_subconfig				:	Set custom configs in below-level priority, seperate configs by commas (example: 'art_of_war,winterwar'). Later configs gain priority. May be overridden by level config. (default "") (*)
sqdmk_superconfig			:	Set custom configs in super-level priority, seperate configs by commas (example: 'art_of_war,winterwar'). Later configs gain priority. May override level config. (default "") (*)
sqdmk_enable_preference		:	Whether to let players use their preferred weapon (if available). If set to 0, a weapon will be assigned regardless of player preference. (default 1)
sqdmk_verbose				:	Enables extra debugging info when using a custom configuration (default 0)
sqdmk_showinfo				:	Whether to show additional game info on hud during play (default 1)
sqdmk_huddraw_element		:	Which huddraw element to use for Squadmaker, only change if conflicts with other mods occur (default 83, must be in range 1-255)
sqdmk_huddraw_nudge_x		:	Shift hud horizontally by this many pixels (default 0)
sqdmk_huddraw_nudge_y		:	Shift hud vertically by this many pixels (positive is up) (default 0)
support_droppable_dm		:	Whether support guns can be dropped in respawning matches (default 0)
support_droppable_obj		:	Whether support guns can be dropped in roundbased matches (default 1)
support_showammobelt		:	Whether to show an ammobelt on machinegunners (default 1)
support_config				:	Support gun configuration, can be 'default', 'realism', 'equal' or a custom config (default default) (**)

Files:
squadmaker
global/DMprecache.scr

---------------------------------------------------------------------------------------------------------------
