# Welcome to the CTF-Dune wiki!

## Abstract

This report aims to provide details of the process followed in the creation of a multiplayer map of Capture the Flag for Unreal Tournament. 
From the early paper design prototypes to the final built version of the map, focusing on the problems we encountered in each phase and how we tried to solve them with the tools available.

## Introduction
We were given a task to create a Capture the flag-type of level for Unreal Tournament in 3 weeks using the Unreal Tournament Editor. Our level is a military laboratory located in ancient castle ruins in a desert. 

## End-user Experience Assumptions
We wanted our level to be accessible for beginners, but also to have special features that are available for more experienced players, such as lift-jumps. 

## Design Constraints
CTF-levels have to often be symmetrical to create equal circumstances for both teams. For this reason, it was also a challenge to create a level that didn’t benefit camping, or some other specific type of gameplay. We also needed to have a map that was simple enough to progress backwards, because the player carrying the flag often has to move facing the opposite direction. On top of this, we had to carefully plan the locations of spawn-points, power ups and weapons. These attributes together with the placement of assets greatly impact the player-experience of the map, possibly creating another unfair power balance. Visiting our sources for this assignment we also learned that levels should not have too much height-difference, but the player still shouldn’t be able to see the end of the map from the other side. In addition to this, level designers should not go haywire with decorations since it hinders the maps readability and lowers the frame rate. However, each team’s side of the map should be indicated with colors in subtle but noticeable ways, for example with small lights or other colored objects. 

The challenges with our design were related to the theme we chose, and were mostly technical. Our level is located in a desert, therefore the sand terrain turned out to be difficult to create. In addition to this, the ready-made asset catalogue was quite limited. Since we did not have time to model our own geometry, our aesthetic choices were narrowed down by this. 

## Initial prototype (techniques and processes)
We started our design process with deciding our theme, and then proceeded to make sketches on paper. Looking at references from popular Unreal Tournament maps, such as Facing Worlds, we arrived at the early concept of the level, which ended up changing quite a lot when brought to life in the editor in the whiteboxing stage. However, the core of the design with the castle in the middle stayed the same since we felt like it provided a variety of interesting gameplay elements.    

## Iteration (narrative explanation + playtests)

Our initial paper prototype consisted of the basic CTF three lane layout, the castle structure in the middle and both bases in each extreme of the map. Due to the limitations of paper sketches, it was hard to translate the variations of depth in the curves of the dunes, so we initially focused on enhancing the two different structures we had: the central part (Castle ruins) and the bases (Military laboratories). Both of these are thought to highlight different playstyles.
The Base has the highest points in the map therefore this enforces high range weapon gameplay while the Castle is a closed space which favours close range combat.

So the first steps we took, to have a fast whitebox reference was to implement both of those buildings. We started with the Castle, and when it was done we proceeded to playtest it individually.
![](https://github.com/GuillemD/CTF-Dune/blob/master/img/Castle2.PNG)

### Internal Playtest 1 - Castle (1v1)
**Environment to playtest**: Central Structure (Castle) with two floors.

**Participants**: Juulia and Guillem

**Goal**: See if the space that has been designed for close combat fulfills the requirements.

**Summary of the playtest**: 
The dimensions of the space, even though it is to be played with close ranged weapons, are too small. Feels like there is no space to maneuver, specially in the ground floor. In the top floor, the gap between platforms is too short, and one player can jump from one platform to another from every edge. After going up the stairs, it is annoying to not have floor in front. Lots of unwanted errors there. The stairs not going until the floor made the players to get stuck sometimes. Also, weapon choice wasn’t adequate: The area in the top floor isn’t big enough for a rocket launcher fight and in the ground floor, grenade launchers aren’t as precise as flak cannons for example. Also, we had to add artificial lighting because there were too many dark places.

**Modifications for next iteration**: 
-	Weapons: Grenade Launchers in the first floor and Flak Cannons in the ground floor.
-	Layout: Increase floor dimensions, adding then more cover in the ground floor to break the open spaces. As a consequence, decreasing longitudinal distance of the map, giving more importance to the castle and having less “Only running” open spaces.
-	Add platform before stairs to prevent getting stuck / Stairs go all the way down.
-	Changing top floor platform layout.

After that, we replicated that with the first version of the Base. In this case, the combat wasn’t the important part of the playtest. Instead, we focused on initial weapon options, timing, potential flag placements…

![](https://github.com/GuillemD/CTF-Dune/blob/master/img/Base_1.PNG)

### Internal Playtest 2 - Base (Navigation flow)
**Environment to playtest**: Team Base and sniper tower.

**Participants**: Juulia and Guillem

**Goal**: Does the sniper tower work?, potential flag positions, checking navigation issues in between floors, weapon placements and type, time to set up a defense.

**Summary of the playtest**: 
Frontal ramp is too thin so it’s really easy to fall of the sides. This is annoying when you are only trying to go to the first floor (no big reward) so it feels like unnecessary trouble for both teams. The crouch-slide dynamic to pick the flag inside a cage feels clunky as players sometimes get stuck. Also doesn’t really feel like you are sliding through a small space… The sniper tower works but it is not motivating to have to go up the stairs (needs to make you feel cool). The lift is good but not having cover makes it too risky. 
The ground floor room is too open (no cover) but teleporting to first floor feels nice.

**Modifications for next iteration**: 
-	Ramp doesn’t need to be forked + wider.
-	Flag area should be more open.
-	Break “openness” in ground floor with partial cover.
-	Add some skill point to the lift (lift jump?)
-	Another mechanism to get into sniper position that doesn’t make it less viable.
-	More cover outside the base.

After testing both structures, we added a basic map layout trying to achieve the verticality  with the dunes and also having the lane layout set up.

![](https://github.com/GuillemD/CTF-Dune/blob/master/img/MapLayout03_Base1.PNG)

### Map test 

**Environment to playtest**: Map layout.

**Participants**: Guillem

**Goal**: Time to get to each base without stopping. Is the verticality of the dunes adequate?.

**Summary of the playtest**: 
A player needs 17 seconds to travel the map from one base to the other.
The verticality seems correct. Gives high ground/low ground diversity. Having no external walls is annoying and it doesn’t fit the theme.

**Modifications for next iteration**: 
-	Adding lateral walls.
-	Adding weapons in the middle of the map to take while running to the enemy base.
-	Adding cover spots to break the open space lanes.
-	Testing map with combat to see if the dimensions still feel nice.

Based on the results of the three playtests, we spent some time tweaking each part of the map that was required and then we playtested it all together.

**Base**:

The base changed quite a lot from the previous version. First, we added cover for the lift and converted the previous sniper tower to a secondary sniper position. It can be accessed only with a lift jump and it has a Rocket Launcher.

The primary sniper position is now placed in a platform on top of the Flag. To get there, it is necessary to lift jump into a back side higher platform and then jump pad into the sniper platform.
It requires some skill, but the advantageous position you achieve is worth it. 
We also added half cover all around the first floor, with a crouch-slide exit in the opposite part of the lift.
The inside of the ground floor now has a wall dividing it. The central part of that wall lets you see the other part of the room and the Teleporter. That Teleporter brings you to the first floor.
The weapons you can find in the base are: link gun, shock rifle, sniper, rocket launcher. All of them are medium to high range weapons.
We also added 4 spawn positions: one in the right side (looking to the middle of the map) in front of the link gun, one in the back side in front of an armor pack and two in the left side.

![](https://github.com/GuillemD/CTF-Dune/blob/master/img/Base2_outside.PNG)

**Castle**:

One of the main changes here was replacing the Pick up in the middle. In the previous iteration it was a weapon, so players had to fight for the flak cannon which would give a good advantage in close quarter combat. The issue was that previously there was no other weapon on the way there to be able to fight for that with the necessary conditions (only link gun was easy to use inside). So now, the Pick up is a UDamage. There are two flak cannons placed below the stairs for each team, and there are grenade launcher on the first floor. Also, the orientation and dimensions of the stairs and upper floor changed. There is still the possibility of jumping from one platform to the other. We also added lateral cover in the first floor, so it’s more difficult to get shot from outside the castle while you are battling inside.
Continuing with the cover aspect, we added two half rooms in the ground floor, with a big health pack inside. It replenishes your health, but there is only one way out so it is risky to go there.

**Map Layout**: 

For the map, we added lateral walls, and also some initial lane cover on each lane and a small detour on the sides with a pack of armor. We also added a minigun in the way to the castle and health packs covered on different places.

![](https://github.com/GuillemD/CTF-Dune/blob/master/img/MapLayout_v2.PNG)

### Playtest 3 - Overall combat + flow
**Environment to playtest**: New castle, new bases + new map cover.

**Participants**: Juulia, Guillem and 6 bots (4v4).

**Goal**: Is there enough cover in the lanes?, Are there enough Weapons and health packs? Test the gameplay flow with the full map and enemies.

**Summary of the playtest**: 
With the current amount of cover in the side lanes, it is easy to pick players up with the sniper. That combined with the dimensions of the map makes it a more defensive oriented gameplay. But a very well coordinated attack, mainly through the castle and getting the UDamage can push enough to get the flag. The castle battles are messy, but fun (a lot of destruction). When on top of the sniper position you can see outside the map, which breaks the flow.

**Modifications for next iteration**: 
-	Modify external walls to fit theme and gameplay.
-	Add more cover to side lanes or reduce map dimensions.

### Adding static meshes, texturing and lighting

In this final iteration, we looked for geometry to build the external walls that would look natural enough to not break the theme. Also adding horizon geometry to fill the map space when in an elevated position. Cover in the map is now in form of desert rocks, statues and ammo crates.

Both bases have their correspondent colours in the floor/ceiling. Also, there are two flags in the castle to guide the orientation of the player when in that central structure.

![](https://github.com/GuillemD/CTF-Dune/blob/master/img/Version3-1.PNG)

![](https://github.com/GuillemD/CTF-Dune/blob/master/img/version3-castle.PNG)

## Reflection & Conclusions
Reflecting on the process of making this map, it’s evident that the time constraints affected the final product, as with any project. Also the lack of prior experience with Unreal shows in some parts, as we probably could have done some things easier and faster.  However, hopefully we accomplished to make some parts work gameplay-wise, though we won’t know what other players will think until we have outsiders doing some playtesting. 

In conclusion, we managed to finish our level within the set time frame and managed to get ourselves more comfortable with Unreal and game designing principles. Reading about game design theory is vital for creating a good level, but you won’t be able to fully grasp the concepts without using them in action. 

## References
https://kotaku.com/unreal-tournament-s-facing-worlds-is-still-the-best-mul-1659822174

http://www.matheuspitillo.com/tt_portfolio/ctf-level

https://www.epicgames.com/unrealtournament/forums/unreal-tournament-development/ut-development-level-design/13109-ctf-level-design-advice-q-a

http://www.benb-design.net/Articles/benb_article02.pdf 

https://www.epicgames.com/unrealtournament/tutorials



