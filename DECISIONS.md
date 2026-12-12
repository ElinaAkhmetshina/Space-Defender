Space Defender
Assignment 10
By Elina Akhmetshina

For this assignment I created 3 types of enemies: walker, speedster and flyer.
Walker - walks from the spawn to the nearest non occupied slot and then damages player (they all with wind-ups and cooldowns);
Speedster - faster, but has less health - fastly runs from one hiding spot to another, until reaches the player;
Flyer - spawns by a differen spawner in the sky, flyes to the waypoint, shoots, and switches places.

One thing to mention - the game doesn't have a victory, so, to count as victory, and count the tries for playtesters, I made them "survive" for 1 minute.

2026-11-11 Playtest: Renata 5 tries, less enemies spawned (Spawn interval from 3 to 5 - for the ground spawner, and 6 to 10 and start delay from 2 to 5).
2026-11-11 Playtest: Semyon 3 tries. Fliyers are killing player too fast (cooldown(2 to 3.5) and wind-ap(0.6 to 0.8) times are increased, and shots before move decreased(3 to 2)).

AI controll: Through this project I used AI to help with calculations, troubleshooting, and complex nodes systems:
2026-11-03  Asked the Claude AI on how to build for Android. Gradle failed with Java 25 and the NDK was r30 - installed JDK 21, switched to NDK r27c and moved GRADLE_USER_HOME out of the Cyrillic user folder.
2026-11-07  Asked to make the gun aim at the crosshair. The aim point ignored the crosshair's render translation.
2026-11-09  Defence-zone slots were cut off on 4:3 screens - changed the camera to Maintain X-Axis FOV so every aspect ratio sees the same width.
2026-11-10  Asked the agent for the Speedster's sight check (distance, angle, raycast). Delayed state changes could overwrite newer states.
2026-11-11  Package Project stayed grey and the command-line build failed - ANDROID_HOME pointed to an SDK without an NDK. Set ANDROID_HOME/NDKROOT to C:\Android\Sdk and packaged with RunUAT BuildCookRun.

Assignment 11

For this assignment I've moved all the Tuning variable into the PDA and DA files;
Made three different levels: level 1 - tutorial, level 2 - boss fight, level 3 - endless;
All the progrees player makes is saved, and can be reseted(with confirmation), or it can automatically go to defaults on delete of the file; 
On the levels player can see how long they have to survive, or can see their score in endless level, which is seen in the main menu.

AI controll:
2026-11-16  Enemies spawned in T-pose with "Accessed None: Stats" - Stats had Expose on Spawn, so the spawner overwrote it with None. Turned Expose on Spawn off.
2026-11-16  Flyers flew between points but never shot - DA_Flyer's Vision Range kept resetting to 0 because a SET node with a Target wrote into the data asset. Replaced it with Get from the asset + SET on the Flyer's own variable.
2026-11-18  Asked the agent for a save system. Used Unreal SaveGame (Saved/SaveGames) instead of JSON; a missing or corrupted SaveSlot.sav falls back to defaults.

Assignment 12
2026-11-24  Did a stupid mistake - my slider event had a SET Save Ref with an empty value, which would erase the save data in memory - AI helped me find the issue and removed it and only set the volume on Save Ref.
2026-11-24  Sliders did not change the sound - pushing SM_Volumes once in Event Init was not reliable; AI helped me moved Push Sound Mix Modifier to the end of ApplyVolumes.
2026-11-25  Asked the agent to help with packaging the project as APK.

Assignment 13
Added events with effects:
1) enemy hit (sparks + white flash);
2) enemy killed (dissolve + hit stop);
3) player hurt (shake + red pulse + hit stop);
4) shooting (muzzle flash);
5) Flyer orb (glow via Bloom);
6) level complete (Victory pop)
A used shader two: M_HitFlash (Unreal's version of the Lerp-to-white flash, via a parameter) and M_Monsters_Dissolve (noise + cut + glowing HDR edge)
Particles: NS_HitSparks and NS_MuzzleFlash - a single burst, short lifetime, fade and shrink, auto-destroy
Post Process Volume: Bloom, Color Grading, Vignette (light values, Mobile HDR on)
Screen shake: CS_PlayerHurt: 0.2 s, small amplitude
Hit stop: Global Time Dilation 0.05 for 0.05 s real time, with a guard against stacking
No memory leaks	one material copy per enemy (created once), not per hit. Effects auto-destroy, FPS is stable at 30-60.

AI Controll:
2026-11-29  Asked the agent what Unreal Engine's tools correcpond to the needed from Unity.
2026-11-30  Built NS_HitSparks from the Directional Burst template (burst once, 20 sparks, 0.2-0.5 s, HDR orange, fade and shrink). Removed the template's ribbon emitter to save performance on the phone.
2026-11-30  AI helped me with hit stop: Delay is slowed by time dilation, so the delay is 0.05s*0.05 dilation; an IsFrozen guard prevents stacking. Only on the killing shot and on losing a heart, not on every hit.
2026-11-30  Helped me add the console commands for showing FPS in the game.

Final
With Renata Akhmetshina!

AI controll:
2026-12-09 The free AdMob plugin is only listed for UE 5.7 on Fab. So, Agents helped me with installation using version 5.7 to get the files,then agent edited the .uplugin (Installed: false, EngineVersion 5.8.0, PlatformAllowList Android + Win64).
2026-12-11  The plugin had no reward callback. Added one: a flag set in AdMobHelper.java's onUserEarnedReward, read through new C++ nodes ConsumeRewardEarned / ConsumeRewardedAdClosed. The nodes only appeared after a full rebuild.
2026-12-12  Asked help - On the phone the aim point was shifted sideways from the crosshair. So, AI Tried converting the crosshair position via viewport percentage, but printing the value showed wrong numbers. Didn't work. So, We reverted to Local To Viewport and turned off Use Display Cutout Region.

Renata's AI Controll:

2026-12-10 Camera control: the crosshair was moved by the custom joystick while the camera stayed fixed -> the crosshair was locked to the screen center and the joystick input was routed to Add Controller Yaw/Pitch Input in WBP_HUD. The camera did not move at first: AI Agent suggested that the cause might be Use Pawn Control Rotation was off on the Camera component. Also Vertical axis was inverted. Look limits were set through PlayerCameraManager View Pitch/Yaw Min/Max relative to the start yaw, so the player cannot look behind.
2026-12-10 Boss: BP_BossProjectile was duplicated from BP_EnemyProjectile and its leftover ProjectileMovement made the sphere roll along the floor after landing, so we removed it; BossStats was None in Class Defaults; the boss stood sideways after arriving, with AI Agent we fixed by rotating it toward the player before each throw. 
2026-12-11 Localization (en, kk, ru): In Play in Editor, switching the language changed the editor language instead of the game. Couldn't find the cause for a qquite long time, aaand then AI Agent found out that the cause is... we tested in PIE instead of standalone game. So, switched to standalone and everything works fine.
2026-12-12 Spawner: the boss never spawned. Count Class was BP_EnemyBase, so the boss spawner counted all enemies against Max Alive = 1; changed it to BP_Boss. The first spawn also only happened after Spawn Interval (100 s), so a Try Spawn call was added before the looping timer.
