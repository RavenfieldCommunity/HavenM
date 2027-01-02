# HavenM Changelog
> [!tip]
>
> For history changelogs, check [Page 1](https://github.com/RavenfieldCommunity/HavenM/blob/26628c863f99de628b9c0bedaf1bd393366aa81c/CHANGELOG.md)

## Update — 1/2/2027
- Added a Ai combat movement system which allow for member on a squad to no longer be dog walk by the squad leader but become their own with seperate movement yet still obeying the formation and order and allow squad members to also try to use more diverse path to a point .
- Added a proper system to disable squad vehicle staggered exit in the mutator.

## Update — 1/1/2027
- Added proper soldier portrait
- Tweaked the AI brain and squad system update so the squad brain doesn't rely on the aiactorcontroller class but on the actormanager class
- Tweaked Player order input activation
- Fixed a problem which result in weird motion sickness inducing effect when aim down sight when using Certain vehicle 
- Tweaked vehicle terrain check so shallow water doesn't stop vehicle from moving through it.
- Tweaked Ai update and Ai vision system for optimization reason.
- Tweaked Ai targeting system.

## Update — 12/31/2026
- Tweaked FPSACTOR ( player input and control) so certain input doesn't get bug out

## Update — 12/30/2026
- Tweaked the Ai targeting and firing.

## Update — 12/29/2026
- Added ability for Ai and Player to deploy Turret using their ammo bag and a customizable option to blacklist turrets in the config so Ai doesn't automatically deploy a functional SAM .
- AI deploy their turret on reaction to taking fire, having target, defenses, Ai will not deploy turret randomly but rather deploy them as reaction to existing threat so you won't see Anti Air Turret being deploy on map without aircraft or not actively having enemy aircraft threat flying around, the Ai will deploy then undeploy their turret on death or when they required to leave, the Ai require ammo box to deploy their turret and Ai squad can only deploy one turret at a time.
-  Tweaked the Ai detection system.
## Update — 12/25/2026
- Fixed damagezone check for ai so they no longer incorrectly flee from damage zone that are no where near them.
- Tweaked helicopter altidue correction error so the heli doesn't have to constantly  adjust their height and lower their speed when flying around.
- Tweaked Ai  detection system 
- Added a check to prevent squad merge/teamcommander from forcing ai squad that are within 100m of their capture objective position so they still can capture their target without being re directed to other order by the teamcommander or squad merge, added a few tweak to the squad brain to make sure they don't override capture movement of ai squad.

## Update — 12/23/2026
- Tweaked firing and missile movement systems.
- Improved AI target detection and acquisition in CQC, where the brain system previously struggled.
- Increased AI update rates for CIWS and vehicles requiring countermeasures, improving reaction times.
- Fixed ground AI targeting logic, allowing squads to engage otherwise unsuitable ground targets only when no better targets are available.
- Improved anti-air targeting so AI stops firing when obstacles block line of sight to aircraft, reducing wasted ammunition.
- Tweaked seated AI accuracy.
- Increased leading-fire leniency, allowing CIWS and anti-air AI to lead targets further along their predicted movement without waiting for additional burst opportunities.
- Improved helicopter passenger drop-off AI so deployed passengers move toward their assigned capture objectives.
- Fixed a bug causing AI to constantly fall over.
- Added a 50m dismount distance for transport vehicles with driver-seat-mounted weapons.
- Replaced several  checks with  to ensure alternative weapons are properly detected.
- Improved weapon configuration tolerance by validating available muzzles and falling back to a valid muzzle when necessary, preventing invalid firing direction calculations.
- Tweaked the AI mounted weapon switching system.

## Update — 12/14/2026
- Tweaked Helicopter pickup .
- Reverted missile guidance
- Tweaked repair system
## Update — 12/13/2026
- Fixed actor not rendering on certain gamemode.
## Update — 12/12/2026
- Updated to the latest EA41
- Tweaked airplane Ai and steering behavior.
- Added a new brain system to try and replace the ai infantry squad processing which make all ai on a squad connected via one brain so the system and CPU should take less load by instead of processing one actor at a time, it process multiple actor in a squad at once so AI squads feel more connected, all squad brain are connected to the team commander.
- Added ability for infantry squad to merge when their member are low, under 3 members with the max merge size of 8 members.
<img width=878 height=505 alt=image src=https://github.com/user-attachments/assets/224a7688-388f-41e1-ba0d-257d95ca47de />

## Update — 12/11/2026
- Optimized the vehicle terrain check.
- Attack runs: tweaked the timing so aircraft can do more attack runs, optimized AI target positioning, and fixed an issue that let AI curve their laser-guided missiles unrealistically.
- New repair system that bypasses the physical check to keep AI vehicle repairs more consistent, plus tweaks to the tracking system.
- Tweaked the missile system — AI movement for both laser- and wire-guided missiles now feels more like the player's and less like an aim hack.
- Increased weapon render cull range to 250m (from 100m).
- Fixed a weird bug that made helicopters bob up and down during attack runs.
- Added a steering checker for airplanes so they react better in certain situations.
- Added an airplane throttle so they don't keep flying at full speed when the enemy aircraft in front of them is too close (prevents crashes when a fighter tries to shoot down a slower bomber).
- Tweaked target-seeking missile smoothing so it looks more natural.
- Tweaked damagezone flee check.

## Update — 12/8/2026
- Hot fix seated visual culling problem.
- Reverted Vehicle culling system because of the increase strain on CPU.
- Reverted AI detection change.
- Added visual culling of actor and weapon, added a 100m culling distance for weapons render, so outside of 100m, ai weapon will stop render to save FPS. 

## Update — 12/6/2026
- Added a new system which try to optimize the way projectile work, turning them into raycast so it take a load off the game + some tweak the ai movement. 
- Tweaked the ai detection code so it more natural.
- Tweaked C4 deployment on Ai so throughout the battle, the ai c4 traps will naturally move forward with the frontline as the ai c4 when drop over 4 time will make the oldest one despawn to save performance. 
-Improved the batching code 
- Added proper visual culling for actor, weapon and vehicles to save up on extra performance 
- Added an ai movement code for line of sight movement for infantry so the ai behave better in cqc environment.
## Update — 12/2/2026
- Added a few general optimization for heli/airplane/vehicle steering behavior and a way to check for high performance impact behavior which only help me but should be useful for general player and bug/performance report.

## Update — 12/1/2026
- Fixed an oversight which result in ai start firing through wall and floor even before they can see their target. 
- Tweaked the thrust input so the heli ai should fly faster now, like in vanilla .
## Update — 11/30/2026
- Improved Ai mounted weapon accuracy (Especially on Ai door gunner on helicopter and aircraft) .
## Update — 11/29/2026
- Fixed passenger Ai keep trying to go toward the heli and not just wait for the heli to land at their position and then get in.
## Update — 11/28/2026
- Latest EA (I might miss something) 
- Fixed a weird bug with the smart ai switching behavior that affect auto firing Mounted weapon vehicles 
- Added better interpolation checker so certain aircraft doesn't explode when spawned under the new interpolate system .
- Removed a watch dog which auto destroy certain scripted vehicle because it check for turret integrity from another bug .

## Update — 11/26/2026
- Fixed slow motion not working
- Fixed Amphibious vehicle not landing correctly.
- Improved RTS commander system.
- Fixed player unable to use weapon when enabled ai can use weapon underwater.
## Update — 11/25/2026
- Tweaked helicopter pick up behavior.
- Added proper interpolation on vehicle corpse .
- Revert some code from team commander so their dialog comeback
- Removed a ridgid body code which result in vehicle bouncing aroud 
- Tweaked general targeting position.
- Fixing the smart weapon switch system to prevent a bug which suddenly allow ai to double fire a tank round
- Added a new system which allow Ai to detect incoming guided (guided/lock on) missile and react to them, Vehicle activate countermeasure to block incoming wire guided/laser guided missile. 
- Remove ai from automatically pop countermeasure for incoming lock on missile if the vehicle themselves doesn't have a missile warning component on them, forcing the ai to relies on the new visual detection system (using their eyes) to detect incoming missile and pop countermeasure.
- Fixed helicopter vehicle start swing around like a grand father clock (only on sofa heli)
- Fixed capture point aircraft drop not correctly scale with the capture radius.

## Update — 11/24/2026
- Re added spectator mode freeze via scroll wheel 
- Fixed a problem with ai squad suddenly given new order by the  team commander when they are capturing a point
- Tweaked Wireguided and laser guided missile so the fire them straight
- Fixed a camera issue compatibility for vehicle spawner mutator on spectator mode. 
- Added a whole new system entirely for Ai pathfinding transition so vehicle now have a better time moving in amphibious pathing maps.
- Fixed ai dismount system bug.
- Optimized the c4 proximity code.
- Optimized a few more ai aiming code.
## Update — 11/23/2026
- Added a periodic check for ai so they can properly transition their pathing type when needed.
- Fixed an issue with Ai amphibious vehicle and watercraft pathing not transitioning correctly.
- Added a radius for aircraft so they drop their passenger around the capture point when within 30m radius of it.
- Improved helicopter steering system  so they fly better smoother
- Added general improvement to the Ai performance, optimize existing behavior so the ai call certain code a few time rather than always everyframe.
- Removal of the exposed vehicle aiming code which result in major fps drop + fixes to repair ai and friendly fire check.
- Fixed a weird issue with ai not repairing their vehicle correctly resulted from the friendly fire check.
## Update — 11/22/2026
- Fixed a problem with Ai sometime using vehicle weapon when outside of the vehicle 
-  Added fix to player order sometime stop working
- Allowed C4(remote detonate weapon) to be used by Ai 
- Added a ability for ai to use remote detonated projectile weapon (C4), Ai deployed C4 will become a proximity trap which explode upon enemy team actor come close to it.
- Fixed an issue with Ai  firing and moving while prone.
- Added proper kill and damage credit if one actor destroy an explosive projectile/grenade/c4 and that thing ended up killing or harming another actor .
## Update — 11/20/2026
- Fixed decal on vehicle not being properly disabled 
- Added a new system for ai using mounted weapon which allow ai to essentially cheat weapon switching system to allow ai to  be more effective without taking away modder limit and intention , 
- Added new option for c4 which allow them to still be detonate if the owner die, and allow them c4 to be detonate if hit with a projectile (don't use them as ERA).
- Tweaked the team commander so they align more and not bypass mapper intended objective movement + added extra dialogs 
## Update — 11/19/2026
- Optimized of the helicopter ai terrain scan system .
- fix ai not reseting their flee behavior.
- Tweaked the flee from damage range code so ai doesn't flee from damage zone that are under them or far above them , I forgot to add that check and ai start fleeing from the damage zone under them especially on mountain range map.
- Tweaked the ai targeting code, an oversight result in ai sometime trying to fire through wall.
## Update — 11/18/2026
- Tweaked the damage zone system currently existing in the game so that damage zone from weapon will not go through vehicle armor and damage the actor inside the the vehicle armor is rated heavy arm or Anti Tank level, allow damage zone to damage unarmored vehicle but will not damage the actor inside if their seat is enclosed. this make damage zone weapon less op but still have their niche against thin skin vehicle and infantry.
- Removed diving feature from ai movement system update
- Added a flee from zone on damage zone and scripted damage zone so ai will properly avoid the damage zone location in addition to their existing flee from behavior when it come to grenade.
- Tweaked suppression so ai doesn't do that when fleeing
- Tweaked ai line of fire for optimization reason
-  Re added the vision check for both grenade .
- Changed the team commander dialog so there more variant with dialog coming from the grunt on the ground as well, tweaked team commander fire support system so aircraft and mortar get used more by the system when needed.
- reduce the repair distance multiplier from 0.5f to 0.1f
## Update — 11/16/2026
- Added a fix for some attack + transport heli not landing properly.
- Added a new system which force the actor seated center position to be in the vehicle center mass , if they actual actor seat is not actually inside the vehicle but in an invisible and unable to fire at by other team ai.
- Tweaked repair movement for ai
- Added a few more friendly fire check for ai so Ai doesn't fire at their target if factors such as splash damage , self damage range is too near, or there a risk of friendly fire if the ai projectile path goes inside another friendly vehicle.
- Removed the FOV requirement for Ai to detect grenade projectile, so they avoid them faster.
- Tweaked aiming system so the ai when force aim firing (the system which activate for 6 to 10 seconds in vanilla that stop ai from firing unless they are pinpoint accurate) , will deactivate itself to allow ai to fire their projectile instantly if their weapon are aiming correctly at their target which should improve vehicle ai aim and fire time in combat.
- Tweaked ai commander spawning so contested spawn block make the ai commander switch the spawn position correctly so there will be a constant flow of ai moving toward their target 
-  Fixed an issue with some ai infantry weapon be come indirect fire weapon when the actor is seated on a vehicle with their personal weapon out
- Fixed a weird bug which make infantry not properly  aiming at their air target.
- Fixed a problem with rocket type projectile when destroyed mid air by another projectile doesn't properly turn off their light.
## Update — 11/8/2026
- Added Indirect target acquiring for ai with weapon capable of doing that. 
- Tweaked Indirect firing arc and tweak the indirect firing weapon type detector + hull movement code to support it
- Tweaked Helicopter so they don't stop checking their terrain when approaching their landing zone and result in a crash within 250m of their landing zone, but they only stop checking and land when they are on top of their landing zone
- Added some changes to the Ai actor update which should fix the ai follower not following their leaders, 
- Tweaked some more expensive void so they only active when needed, 
- Tweaked movement update code on the actor side so they only active on movement of the actor 
- Tweaked some bool check for ai and actor side so they are not firing all the time ,  even footstep are now optimized. 
-Added a new hitbox system which closely follow the human anatomy rather than just (the higher you hit on the body the higher the damage) 
- Improved the ragdoll system and fixed a weird player ragdoll snapping bug 
- Added some detail improvement to the based system to showcase more consequences  
- Fixed a weird problem with grenade where they explode twice when hit by another projectile.

## Update — 11/3/2026
- Tweaked the contested spawning code so the ai properly get blocked from spawning.
- Fixed a problem with the ai on one side not spawning when enabled the contested spawning blocker when in spectator mode
## Update — 11/2/2026
- Added a tweak to prevent ai rarely just allow to use mounted weapon when they are not even seated on a vehicle.
- Added a safe guard for LETMS type vehicle sometime just loose their barrel and become useless ( the game auto destroy the vehicle with that issue )
## Update — 11/1/2026
- Added an optional modifier which stop actor from spawning in capture point that are under attack/contested
- Tweaked helicopter ai movement code when taking off
- Tweaked actor movement code.
- Removed AI lower update rate when taking fire.
## Update — 10/31/2026
- Tweaked Helicopter behavior.
## Update — 10/30/2026
- Added A shooting currently held weapon ability when swimming so both ai and player can enable this via the mutator which remain off by default.                                  
- Added some tweak to ai movement and pathfinding so the Ai should move more smartly in different situation.
- Tweaked some aiming behavior and added the ability for ai to target other location on their target vehicle if they can't aim directly at the vehicle driver.

## Update — 10/29/2026
 - Tweaked AI movement
 - Tweaked Missile movement.
 - Tweaked Ai weapon effectiveness switching.
## Update — 10/28/2026

### AI Commander
- Added a Commander AI for both teams in all modes **except SpecOps and SpookOps**.
- The commander nudges and directs AI squads toward its agenda based on the active gamemode.
- Currently, the commander prioritizes getting vehicles out and running so AI don’t sit idle.
- The AI commander “thinks out loud” while directing. You can toggle this on or off in the new mutator config.

### Vehicles
- Fully implemented the gear system into AI vehicle code.
- AI are now more proficient at using vehicles that have a gear system.

### Fixes
- Fixed camera and rigid body updating. This should nearly eliminate the rubberbanding effect, where a moving object appears jittery when the player camera moves at the same speed as the object.

### AI Behavior
- Tweaked AI weapon-switching behavior and grenade danger zone checks.
- Tweaked helicopter AI.
- Tweaked AI helicopter code so helicopters no longer wobble when attacking ground targets.
  - Helicopters may still lean/roll into attacks when engaging aircraft, but that’s the only case.
  - AI helicopters should now have better flight and attack-run performance.
- Added a quick throw system for smoke and supply packs, similar to grenade behavior, so AI can throw them more easily.
- Tweaked Ai center position so instead of pointing at their stomach, it point toward the actor chest and neck position so AI can have a better chance at fighting target in cover overall.
- Tweaked some melee movement code.

### Cleanup
- Removed and disabled the staging attack code. It is now redundant and should be removed.
## Update 10/17/2026
- Improved AI vehicle driving/halted movement and casemate tank aiming; unarmed drivers now turn toward gunner targets when halted. Re-added single-operator AI behavior (driver switches to gunner when target is near, or exits unarmed vehicle to engage nearby enemies).
- Added ground-AI tick reduction when no active target (aircraft excluded) for performance.
- Tweaked armed-vehicle AI scavenging, AI repair distance/movement, AI aiming/update rate, and AI weapon switching for easier future expansion (AI/subweapon).
- Added a skill-scaled delay before AI throws grenades after spotting targets.
- Tweaked AI suppression to skip targets more than 20m from last seen position.
- Fixed AI grouped targeting not activating; optimized AI aircraft/projectile targeting.
- CIWS now off by default unless the mutator is active/loaded with HavenM; improved SpecOps AI patrol behavior.
- Significantly improved AI leading against ground targets and fixed AI update/respawn reset issues.
- Reworked SpecOps to work better; tweaked helicopter AI movement and attack-run distance.
## Update 10/6/2026
- Changed Ai tank driving behavior
- Made a new system for enemy ai infantry in specops mode
- Tweaked Ai leading code so they scale with the game time so slow motion doesn't mess up the ai leading.

## Update 10/4/2026
- Redo the entire code + updated it to the latest version
- Optimized some existing code (helicopter raycast, ai combat decision and weapon switching)
- Improved ai Airplane flying ability allowing ai when dogfight do better maneuver and smoother combat movement.
- Improved ai ability to track and lead their target when intercepting aircraft and projectile target.
- Rework the staging attack code so ai start attack after a set time limit is finish so they don't stay still forever.

## Update 9/18/2026
- Tweaked helicopter ai movement.
- tweaked mortar targeting.
- Fixed Ai not entering vehicle that are in water.
## Update 9/16/2026
- AI Squad Staging System: AI squads now gather and build up their numbers at their squad spawn position until enough units are present (2 or more squads) at the staging point. Once the threshold is met, they immediately advance to attack their capture point — creating a defend-and-attack system that improves both AI defensive and offensive capabilities.
- Improved Ai accuracy and lead behavior.
- Improved ai prone behavior check.
- Improve vehicle driving behavior (fixed ai getting stuck/ not reversing ), improved and simplified casemate/slowturret/normal armed vehicle behavior.
- Fixed an issue where scripted turrets spawned with AI onboard would not function
- Improved AI weapon-switching behavior for better responsiveness and reliability
- Tweaked vehicle behavior for more natural and consistent handling
- Fixed and improved code related to AI vehicle reversing
## Update 9/11/2026
- Fixed a weird issue with ai on horn/auto repair weapon keep trying to target enemy + some tweak to ai helicopter movement behavior 
- Fixed heli take off too quick when getting boarded after spawning.
- Fixed Ai sometime poke their body out of their seated vehicle.
- Improved helicopter movement and behavior.
- Fix up some code when it come to stuck checking of aircraft and vehicle that are getting stuck underwater.
- UPDATED to the latest EA39
## Update 9/7/2026
- Added a clamp so that aircraft (heli and airplane)doesn't fire as soon as it's projectile and hit their target but only when within effective range (doesn't affect guided missile and lock on)  
- Fixed airplane bombing check so they don't sometime fire when their target is behind them.
## Update 9/5/2026
- Removed the ground vehicle steering system (obstacle dodging behavior) for simplification of the ground ai vehicle behavior.
- Fixed ai going full throttle when on casemate tank.
- Change the heli movement code so that their general obstacle dodging/steering are only active when the heli is doing volatile movement such as attack run / disengaging.
- Added a new system which have heli picking up their passenger if they somehow forget them when taking off.
- Added few new code in the update() side so that aircraft when having target will always try to shoot more .

## Update 8/24/2026
- Added a new system which force vehicle to hull turn so it's turret of slow speed can get on target faster .
- Added a few code which will hopefully fix some weird issue with ai capturing and order movement    and should fix  a problem with ai leaning weirdly.
- Fixed helicopter flying too high.
- Fixed ai in the player squad not rotating their turret for combat when on a stationary turret vehicle.
## Update 8/16/2026
- Added a new reposition and steering code for vehicle.
- Removed the muzzle on target check for the halt in aitarget
- Added seated exclusion for actor inside vehicle so that the explosive penetration doesn't damage them.
- Added a projectile collider configuration support in accordance with the new mutator update which added the ability to do so.
## Update 8/13/2026
- Fixed up Airplane bombing run
- Added a new Bombing / strafing system which allow ai to fire more accurately when they do attack run which involved using a more reliable spherecast system 
- Fixed a few problem with Ai repair behaviour
- Fixed up the culling code so ai doesn't get culled as much when looked at by player and Increased the culling distance to 6000 from 1200
- Improved ai vehicle movement.
- Fixed the boat code not working.
- Added a new behavior which allow Ai infantry to get toward a nearby supply box and resupply.
- Tweaked the ai update code.

## Update 8/3/2026
- Fixed projectile interception not working.
## Update 8/2/2026

* Removed the requirement for AI ground vehicles to must have the same order as the nearby squad before picking up nearby squads up, allowing them to transport squads more naturally.
* Tweaked various systems and implemented a new aggressive AI culling system. Actors now render only when visible to the player or spectator camera using frustum culling, occlusion raycasts, allocation-free , cached visibility checks, and vehicle support. Nearby AI skip expensive checks, reducing rendering overhead and improving performance in large battles while minimizing pop-in.
* AI outside the player's view now skip tick updates(Except ai in combat or having a CIWS target). 
* Fixed penetration settings only applying in Spec Ops. Penetration can now be customized correctly across all game modes.

## Update 7/30/2026
- Improved ai driving code.
- Tweaked ai threading code.
## Update 7/29/2026
- Improved Penetration code .
- Updated to the latest patch .
## Update 7/28/2026
- Added a new melee system to enhance ai behavior when using melee weapons (taken from PAIO with permission + allow it to support melee subweapon like bayonet as well)
- Reverted a few codes that no longer work or work but doesn't leave enough impact on the game (mainly around ai)
- Added a code which allow ai driver to dynamicly switch to their empty mounted gun seat if it is the only member in the vehicle (the driver only switch to gunner if it is near an enemy and the vehicle is either defending or attacking a capture point and it get near enough so the driver would switch to mounted weapon when needed, only if the driver doesn't have a mounted weapon of it's own)
- Removed ai taking cover restriction so ai go into cover more often (taken from PAIO with permission)
- Tweaked the ai vision code so ai doesn't raycast it's eyes toward every enemy it can see and limit it to the nearest 12 enemy only, this Improve ai target acquisition so ai would focus on the nearest target first  and not on some far off enemy, this result in more successful ai assault and ai teammate coordination with the player.
## Update 7/23/2026
- hotfix , projectile and proximity projectile and CIWS not updated.
## Update 7/22/2026
 - Updated to the latest version.
 - Added a tweak to ensure that the mutator save to config
## Update 7/21/2026
 - Improved specops spawning code / Tweaked for the latest mutator update.
 
## Update 7/19/2026
- Improved ground vehicle ai steering .
- Improved helicopter ai vehicle movement .
- Fixed an issue with specops exfil wave infantry spawning not respecting the delay set by the mutator.

## Update 7/15/2026
 - Improve airplane codes and improve lean ability for ai so they don't twitch as much and respond better to ai movement with ai now lean toward the direction that they are moving when they are moving to the side.
## Update 7/14/2026
- Updated with more options for specops to be customized (enemy spawn distances and infinite ammo for teammate in specops).


