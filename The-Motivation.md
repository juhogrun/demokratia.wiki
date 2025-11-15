## The Problem

For starters, let's see how the world (of Warcraft) looks when you are using the default user interface:

<img width="420" height="287" alt="image" src="https://github.com/user-attachments/assets/efcd34d5-bbd2-4e52-87f9-9205a78f789e" />

You can see the enemy health and on-going casts. There is no indication of enemy cast targets on the nameplates or the party unit frames, but at least you can see the cast target for one enemy from the target of target frame. You also get to see the target marker icon and and the dragon emblem indicating whether the enemy is elite or not. You can't get much information, and all the information you get isn't even useful. More on that later.

Then let's take a look at a competitive player's combat user interface:

<img width="554" height="402" alt="image" src="https://github.com/user-attachments/assets/0f964aa9-f5cc-4c28-b15e-203954dfbf06" />

Now that's different. You get quite a lot of information, and that information is necessary to play at the highest level. Enemy cast targets are shown on the unit frames. A set of cooldown indicators is paired to the party unit frames, and there are also separate cooldown lists for specific spells like interrupts and AOE stops. These cooldown lists are used to coordinate the usage of these spells. If a party member has no defensives available or active, you can see it immediately and apply an external defensive on them when you see on the party frames that a deadly bolt is about to land on them. Also, somebody can watch the interrupt and crowd control cooldown lists and call out in voice comms who should be using the next spell in those categories. The nameplates are coloured according to mob type to make it easier to see which type of enemies you are fighting. However, the design could be a lot better. For example, there is an insane amount of overlap on the nameplate section of the screen, and therefore it is quite hard to see what is actually going on. It is hard to see even the colours of the nameplates.

To find out more information about the enemies in the dungeon one could think that they should refer to _the Adventure Guide_:

<img width="386" height="232" alt="image" src="https://github.com/user-attachments/assets/52b21f12-fb95-4984-a92d-15ca514206fd" />
<img width="219" height="234" alt="image" src="https://github.com/user-attachments/assets/93b9a8ea-03a9-4672-851e-a0e31f5b61e7" />

The Adventure Guide, however, has no information about the enemies in the dungeon, except for the bosses.

## The Analysis

The default user interface shows pretty much no useful information, leaving the player totally stranded in the sea of game mechanics. A beginner has zero chance of understanding what is going on in an end game dungeon, or what they should or could do. The enemies are just a swarm of red name plates, and then you die to an ability you never knew existed or was targeted at you.

To play high-end content, you obviously need a lot more than the default user interface provides. The players are resorting to plethora of different, separate solutions mashed together to overcome the challenges the game poses at them. The result of this is an user interface that is, quite frankly, an abomination you could not ship to paying customers.

Combat in high-end dungeons primarily consists of
* Gathering "the pull" of enemies based on their positions, abilities and the group's capabilities to counteract them.
* Interrupting or stopping all spells to avoid the party getting killed. There are basically no interruptible spells that can be let through unless the target is prepared to press a defensive ability to soak it.
* Dispelling the party and the enemies.
* Using defensives to live through the casts that slip through as well as the scripted mechanics. Also giving external defensives to those who need it.
* Healing the damage done to the party, reacting to the casts that slip through while also healing through the scripted mechanics.
* Doing damage to the enemies prioritizing either the highest health one, or the one that is so dangerous that it needs to die before it kills the group.

Ideally the user interface should nudge the player towards doing these tasks correctly. 

## The Solution

### The Pull

First of all, let's start with the pull. To make informed decisions about it, one needs to know the capabilities of the enemies. Very often people use nameplate modifications which identify different mobs with different colours, but which really do not tell much about what the mobs actually do. Additionally, people just follow pre-planned routes downloaded from the internet, without really knowing why things are done as they are.

This is a natural state of affairs considering the game does not provide anything to help with the task of enemy identification, apart from their names and the "elite" insignia on certain enemies. However, that does not need to be the case. Let's identify things that matter when choosing the group of enemies to pull together:
* Can the enemy be crowd-controlled using stuns and such?
* Which spells does the enemy cast? (Interruptible or not.)
* How often does the enemy cast the spells? How long until the first cast of the spells from the pull?
* Does the enemy have interruptible spells?
* The positioning of the enemy. (Judging the distances.)

It turn out all of these can be algorithmically determined and information about them added to the user interface, without any need for further maintenance. 

In general, lieutenant and boss enemies cannot be crowd-controlled. Thus identifying those and separating them from other enemies is enough to help the player identify which enemies can or cannot be crowd-controlled.

The spells and the timing of those can be determined during run time and put into an database for future use. Alternatively, the game can use the values from its internal database to provide the same information. As Demokratia has no access to the game's internal database regarding these values, it uses the former approach.

This information about the enemies can then be concisely presented on the nameplate.

The nameplates can be coloured according to the enemy "rank":

* <img width="180" height="28" alt="image" src="https://github.com/user-attachments/assets/ee5e97ec-b07b-4fe8-9c45-867ed676c427" /> Neutral. Crowd-controllable. Does not attack you unless you attack it first.

* <img width="182" height="36" alt="image" src="https://github.com/user-attachments/assets/86b75c24-4c9d-4a7d-b023-7299fb18ef4b" /> Normal. Crowd-controllable.

* <img width="165" height="35" alt="image" src="https://github.com/user-attachments/assets/55a8938e-7c01-4bfb-a065-333cb092e6ce" /> Lieutenant. Cannot be crowd-controlled.

* <img width="166" height="30" alt="image" src="https://github.com/user-attachments/assets/5076bfee-a961-4f1b-b67f-4af8c9537478" /> Boss. Cannot be crowd-controlled. Engaging the boss in combat starts "a boss encounter."

Notably, enemy being "elite" or not is not really important at all in the dungeon setting. Most enemies are elites anyway. It is strictly a thing for outdoor content where "elite" signifies opponent higher in strength compared to other ones. Thus indicating the "elite" status is unnecessary clutter in the user interface in end-game content.

Nameplates of further away enemies can be faded out and/or made smaller.

<img width="288" height="136" alt="Screenshot 2025-10-15 162158" src="https://github.com/user-attachments/assets/04dc2bea-04fe-4a16-bf87-454c9777c510" />

Nameplates of enemies not in combat with you can be further faded away to more easily identify what is already pulled and what is not.

<img width="761" height="149" alt="image" src="https://github.com/user-attachments/assets/616d591e-ad6c-43f9-80af-731bc100f4d4" />

Enemy spell icons can be shown on the side of the nameplate. These icons have multiple purposes: Out of combat the spell icons act as the missing "Adventure Guide" for enemies. You can hover your mouse over the spells and check the tooltips for information about the spells. This helps beginners and advanced players alike, helping everybody understand what kind of enemies they are up against. This should reinforce learning the fact that enemies are not just random target dummies and instead are to be taken seriously and their abilities could and should be viewed as important part of the game that you should learn about. The icons appear on all mobs in the outdoors too, starting the learning process early on in the gaming career. And when players die, they can then easily connect the dots between their death log, and the enemies and their spells in the dungeon. And if you are not interested in any of that, I guess you can just turn the spell icons off.

<img width="318" height="145" alt="Screenshot 2025-10-15 173310" src="https://github.com/user-attachments/assets/03ea6ecc-02f8-454e-86be-b59adb934baa" />

The icons have two numbers on them. The bottom one shows the time to cast the spell when the mob is engaged. The top one shows the interval between casts after the first one. Having this information is really useful for skilled timing of pulls, where different enemies are pulled at different times, yet end up casting their spells at the same time. This does not need to be something only people with supernatural memory can achieve. Having this information in the game, shown in a neat manner does not take anything away from anyone. Skilled players are able to use this create amazing things, some will take note and learn to become more skilled, and maybe others will do nothing with the information and might even disable the display for cosmetic reasons.

As the enemy enters combat, the spell icons are no longer reacting to mouse over hover (unless a specially assigned key is pressed) to avoid cluttering the UI with unnecessary tooltips. The large number starts counting down to zero, and when the mob casts the spell, the countdown starts again. Spells with no interval between casts time associated to them (the small top number on the icon) can just vanish from the nameplate after the first cast.

<img width="349" height="46" alt="image" src="https://github.com/user-attachments/assets/2c614527-70b6-4628-bac5-568ee77b02a9" />

In boss encounters the boss mod, either one internal to the game or an addon, can take over the timers and show only timers deemed appropriate for the design or the needs of the players. Demokratia can distribute boss mod spell timers to the according boss enemies' nameplates as long as the boss mod uses correct spell identifiers for the timers.

<img width="930" height="212" alt="image" src="https://github.com/user-attachments/assets/0bd010fc-989a-4ba3-9a18-2d12453b2202" />

The enemy spell icons can be enabled separately for out of combat, for in combat and for boss encounters, according to the player's liking.

Enemies casting interruptible spells have an indicator attached to their nameplate, coloured based on approximately how many players are needed to keep it from casting using interrupts. The number on the right side of the coloured indicator tells how many players are expected to be interrupting the enemy:

<img width="271" height="43" alt="image" src="https://github.com/user-attachments/assets/49dd6702-b4bc-4965-9f58-9a19350725c5" />
<img width="261" height="39" alt="image" src="https://github.com/user-attachments/assets/61d3ddbf-b707-492c-914d-3e916f766d5d" />

Having this information in the game is something that helps beginners and advanced players alike. Players should be interrupting spells, and seeing the indicator lets them know that this task is about to be realized. Players should also know and learn that not every caster enemy is the same, some require more interrupts, others less. When pulling enemies, there is only so many casters you can have in the pull and have casts not go through, or even live as a group. Learning all this should and could start early on, instead of when players are absolutely forced to learn it in the highest end content possible. Having this indicator is a subtle yet effective way to achieve all of that. Traditionally players have been using nameplate mods to colour casters differently, based on manual and arbitrary correlation between enemy type identification and different colours. The algorithmic solution that Demokratia uses can replace that completely, while also doing the colouring consistently, reinforcing learning. Having a separate indicator instead of colouring the entire nameplate also allows the nameplate colour remain consistent, based solely on the enemy "rank". These attributes are orthogonal, and so should their indicators be.

### The Interrupts and Stops

When engaged in combat with the enemies, they will start casting their spells. These spells cannot be allowed to be cast, so they need to be either interrupted or stopped with crowd-control spells. The general approach to handling this is assigning markers to party members, who then apply their marker to the enemy they choose to interrupt. Or the leader or the tank applies markers to the enemies, and the party members interrupt the enemies that have their markers. Demokratia has options to match both of these playstyles. It matches players the with markers, and the leader can automatically apply markers to enemies that are identified as casters, or the party members can mark enemies on their own, automatically using the marker Demokratia assigned to them. In both playstyles players assign the marked target as their focus target, and often interrupt the target without even looking, based on sound cues.

When player casts an interrupt or a single target stop spell, Demokratia plays a quick sound effect. This is to add feedback to the key presses, so you know if you actually casted your spell already or not.

The list of Demokratia assigned markers are also shown on the UI and the list can be printed into the chat:

<img width="128" height="31" alt="image" src="https://github.com/user-attachments/assets/20fe0433-c13e-446d-8552-5211dc3e9b3e" />

When multiple players need to interrupt the same enemy, there is an obvious problem: the enemy can have only one marker assigned to it. First of all, let's tackle the problem of how to know how many players are already focusing the particular enemy. We add a feature to the "interruptable spells" indicator on the top of the nameplate, and show how many players are focusing the target:

<img width="174" height="39" alt="image" src="https://github.com/user-attachments/assets/53ed8038-f17a-4d98-bc31-2f17e0552f77" />
<img width="174" height="39" alt="image" src="https://github.com/user-attachments/assets/53eeadf9-9cac-49ef-9fe5-a4a352424288" />
<img width="174" height="39" alt="image" src="https://github.com/user-attachments/assets/2aecc514-232f-4577-b8bd-7b1f4d7425e8" />
<img width="174" height="39" alt="image" src="https://github.com/user-attachments/assets/50d771df-ad5a-40fd-ba25-2af420bbfdf0" />
<img width="170" height="37" alt="image" src="https://github.com/user-attachments/assets/d865b4a9-c17d-42c0-961d-31b547adaedd" />

The number on the left side of the coloured indicator tells how many players are focusing the enemy. A portion of the indicator is also coloured to show how many interrupters are already focusing the target compared to how many are allegedly needed. This design helps people understand that they should be focusing the targets, as it has a direct impact on the nameplates.

Then there is the problem of who should be focusing a particular target when multiple interrupts are needed. This instantly leads to another problem, deciding who should be using their interrupt at any particular moment, because wasting two interrupts on a single enemy spell can bring doom to the group as a whole. For example, the party members can agree on a system where the person responsible for focusing a target with a marker acts as a pair with a person responsible for another, so when either one of the markers is missing, they take turns on a single target. The same system can be extended to more players on a single target, or multiple targets requiring multiple interrupts. Then the players use addons to communicate whether or not their interrupt is available, and then they either use the addon's list of cooldowns to make their decision to interrupt or not, or have a single person look at the list and do the decision for them. Sounds quite easy in theory, but the implementation is another thing completely. The key to success with this kind of system is repetition. The players who do this do it with the same group of players, doing the same pulls over and over again, teaching themselves the coordination required. When they need to adapt for new strategies or new dungeons, or need to replace a player, they can take their muscle memory with them. However, there is nothing in the game that helps with this process, and a very small minority of the players ever play in a coordinated group like previously stated.

This is where Demokratia steps in and extends its helping hand.

Demokratia teaches and reinforces the gameplay pattern of setting focus on the interrupt target, guiding players of all skill levels to play the game in an uniform way that even the professional gamers can agree on. When a player is assigned an interrupt target, they get an audible alert and a nameplate is highlighted for them to see:

<img width="197" height="53" alt="image" src="https://github.com/user-attachments/assets/25ccea85-dd99-43ba-a46e-69e8f7f8f05a" />
<img width="227" height="52" alt="image" src="https://github.com/user-attachments/assets/67d5d37f-5244-4168-8fa7-de88468d7e11" />

The highlight is removed when the player actually focuses the target. Demokratia can assign interrupt targets for all players in the group, trying to match the amount of interrupts needed for each enemy.

When multiple players focus the same target, Demokratia will create a schedule of interrupt spells to use on the target. When the player is next in line to use his interrupt, Demokratia tells so. When the focus target is casting and the player is expected to use his interrupt spell, Demokratia tells so. In addition to audible alerts, there is a set of icons that the player can check to verify the current situation with the interrupt schedule:

<img width="115" height="170" alt="image" src="https://github.com/user-attachments/assets/747d349d-5a06-4917-9f04-aea5495e428d" />
<img width="120" height="180" alt="image" src="https://github.com/user-attachments/assets/4efb553e-90f8-4783-9277-f14b9060fe49" />
<img width="122" height="178" alt="image" src="https://github.com/user-attachments/assets/0e82b482-bc9e-4fa7-b30d-fe5c97580c94" />

Every player sees only the interrupt schedule for their own focus target, minimizing clutter in the interface.

These features will help beginners and advanced players alike. But Demokratia will not focus the target automatically, or move in position to interrupt, or actually perform the interrupt. Even with Demokratia the player is able to not focus target any enemy, waste his interrupt on wrong target, use it at the wrong time, or just forget to use it. The player is still in control and needs to play well. Players need to be doing correct things, things that a beginner could not even imagine they need to think about. With Demokratia they could learn that they need to interrupt, learn to coordinate their interrupts, and possibly overcome the forever problematic issue of co-operating with their fellow humans. Demokratia will guide them on path to becoming better players.

When all interrupts are spent, the mobs are silenced, if available, and then stopped time after time (or vice versa) until the interrupts are out of cooldown again. Sometimes there are enemies that need to be stopped regardless of the status of the interrupts. Regardless, these stops should not be overlapped or it can lead to a disaster. Again, players can agree on a convention on how to use the stop spells, and the few coordinated groups that exists will do this, using addons and the cooldowns lists they provide as help.

Building on top of the previously introduced indicators, Demokratia can obviously schedule silences as well.

<img width="123" height="181" alt="image" src="https://github.com/user-attachments/assets/657f9d18-1999-4398-aaa2-7491c1f59ff8" />

And stops:

<img width="118" height="174" alt="image" src="https://github.com/user-attachments/assets/b2e69d3e-346f-4f60-a4c9-68226501ffa6" />

Currently active silences and stops are shown on top of the respective indicators.

Additionally, Demokratia assigns everyone a target marker

Overall, the interrupt assignment, and the interrupt, silence and stop sequencing are similar in spirit to the new Assisted Highlight feature. It provides directions on what to do, but does not do it for you. Players wanting to achieve peak performance still cannot rely on Assisted Highlight, and the same goes for the these features of Demokratia. Competitive style pulls featuring complex crowd control will still require human touch to orchestrate it all, as they should.

### The overall design of the enemy nameplate

The nameplates should be designed to be easy to view on their own, and while a dozen of them are on the screen. At the same time, they should be showing the relevant information the player needs to effectively fight the enemy, and not show the information they do not need.

When the nameplates are stacked on the screen, any dynamic size increase on the top or the bottom side will cause overlapping with other nameplates. 

<img width="131" height="250" alt="image" src="https://github.com/user-attachments/assets/5196da9e-399f-401a-8354-0113031ec10b" />

Hence the nameplates should generally grow only sideways when showing and hiding indicators during combat.

<img width="132" height="288" alt="image" src="https://github.com/user-attachments/assets/4f97ee14-2243-4143-bf26-4fedf493dd67" />

In Demokratia design, this is achieved by placing all the enemy buffs on the right side, player applied debuffs over the bottom half of the healthbar portion of the nameplate, and the cast bar over the enemy name, on the top half of the healthbar portion of the nameplate. Target marker and enemy spell icons are anchored the left side of the nameplate. Obviously nameplates in movement might still overlap, but that cannot be helped.

The enemy name is abbreviated because that way the name fits in the nameplate, and you do not actually lose any useful information by doing that. The last part of the name is show in full, and that is what usually describes the enemy fully. "Darktroll Shaman" or "D. Shaman", "Frostwhelp Shaman" or "F. Shaman", no real difference there.

The spell names on the nameplate cast bar are abbreviated as well, for the same reason. That can feel weird at first if you are not used to it, but getting used to it takes no time. All you care about is the last part of the name. "Bolt", "Barrage", "Spray", seeing those is important because they are different. But there is no real gameplay difference between "Acid Spray" and "Voidshadow Spray".

Placing the cast bar over the enemy name is quite natural if you think about it. When the enemy is not casting, it is most easily identified by its name. When the enemy is casting, by far the most important identifying information is the name of the spell being cast, and you do not care about the enemy's name at all at that very moment. The name is occupying prime real estate, and the cast bar deserves to be there when it is visible. If the cast bar instead grows out of the nameplate, it is very likely to be overlapped by other nameplates in a real pull situation.

The most important thing to know about enemy casts is whether or not you can interrupt them. In high-end content all the interruptible casts are pretty much equally dangerous, so highlighting different spells by "dangerousness" is not that useful. Hence the cast bar is coloured solely based on your ability to interrupt the spell:

* <img width="209" height="39" alt="image" src="https://github.com/user-attachments/assets/e529fe75-04b2-477a-af7a-20b8ddca601e" /> Spell cannot be interrupted

* <img width="209" height="39" alt="image" src="https://github.com/user-attachments/assets/98fc14a4-7d88-4d49-8cb7-9444f4cf902c" /> No interrupt available

* <img width="209" height="39" alt="image" src="https://github.com/user-attachments/assets/c70d550a-11c7-4eae-ae07-6738a2ad7612" /> Primary interrupt ready before the cast ends

* <img width="209" height="39" alt="image" src="https://github.com/user-attachments/assets/0cb37fe9-485c-404b-a97b-248a276866c8" /> Primary interrupt ready before the cast ends, secondary interrupt ready

* <img width="209" height="39" alt="image" src="https://github.com/user-attachments/assets/fa4b0815-c4e9-484b-91d0-93913bc058d8" /> Both interrupts ready

* <img width="209" height="39" alt="image" src="https://github.com/user-attachments/assets/fc67a565-6d58-4d11-bcfd-03702449e766" /> Only secondary interrupt ready

* <img width="211" height="31" alt="image" src="https://github.com/user-attachments/assets/f79f3fb5-4ad9-4baa-baae-e0c93e8368c4" /> The cast name text colour changes when the player is out of range to do the primary interrupt

Secondary interrupts are spells like Avenger's Shield and Sigil of Silence. Primary interrupts are spells like Rebuke and Kick.

The left end of the cast bar has a marker indicating if it is somebody else's turn to kick: 

<img width="38" height="40" alt="image" src="https://github.com/user-attachments/assets/2701959a-5907-47cf-a837-2146c8a99f76" />

Or nobody can kick:

<img width="38" height="40" alt="image" src="https://github.com/user-attachments/assets/3d42b9dc-7670-457a-8363-0248b7aab4bf" />

There is no marker if it is your turn. The size and colour of the marker are obviously configurable, as is almost anything in Demokratia.

The cast bar is the obvious place to put all this information about interrupt availability. The eyes should be where the action is, and in this case the action is on the nameplate's cast bar, not on the action bars or anything else that tracks cooldowns.

The border of the nameplate gets thicker when the enemy is casting on the player:

<img width="187" height="52" alt="image" src="https://github.com/user-attachments/assets/80d79860-f7b6-467f-a7d6-b3081424df8a" />

The border is coloured according to threat status. Green is good, red is bad, purple means something like a pet or elemental is tanking.

The nameplate properly highlights when mousing over, including the cast bar:

<a href="https://github.com/user-attachments/assets/bcba1f33-ffb1-4aab-87b4-bd84daf0caff"><img alt="image" src="https://github.com/user-attachments/assets/bcba1f33-ffb1-4aab-87b4-bd84daf0caff" /></a>

If the image is not animated, you can click the image to view it separately.

Focused and/or targeted nameplates are emphasized:

<img width="168" height="39" alt="image" src="https://github.com/user-attachments/assets/12c0a0b2-4649-43b4-b1b3-85819d8e88fe" />
<img width="170" height="33" alt="image" src="https://github.com/user-attachments/assets/ef8b7736-67d1-4dd8-bea8-115771886892" />
<img width="252" height="49" alt="image" src="https://github.com/user-attachments/assets/3f1d6168-798b-457d-8c42-3f77346d19fb" />
<img width="248" height="47" alt="image" src="https://github.com/user-attachments/assets/08d4c43c-4c29-4aee-bb3c-fbc0aeda7b0f" />

Default, focused, targeted, and targeted and focused nameplates, in order.

Dispellable buffs on enemies are emphasized and the tooltip is visible on mouse over hover, for educational purposes.

<img width="490" height="251" alt="image" src="https://github.com/user-attachments/assets/8f62cfac-4c6f-4b42-a83b-4d8583bffc16" />

Important debuffs applied by the player appear on the same fixed positions so that it is easy to see at glance if a debuff needs to be (re)applied:

<img width="246" height="46" alt="image" src="https://github.com/user-attachments/assets/7a85a46f-5f43-42d9-a021-145ac72cec87" />
<img width="251" height="49" alt="image" src="https://github.com/user-attachments/assets/7f87e743-bbb6-4eaf-b46c-04bc54a5ea2c" />
<img width="246" height="48" alt="image" src="https://github.com/user-attachments/assets/ba04bfeb-b26c-4412-b83e-f7bfc63817b1" />
<img width="252" height="51" alt="image" src="https://github.com/user-attachments/assets/a05b0868-bee5-4f83-8004-00cd6ec97e38" />
<img width="249" height="48" alt="image" src="https://github.com/user-attachments/assets/45c26126-eb18-4878-8202-2fd401f20445" />

### The defensives

Active defensives and externals are clearly visible for both the player and the party. The player sees a separate indicator icon for each of his own active defensives and externals in a position that he cannot miss, and party frames show active defensives and externals on each player. The player hears audible notification when getting an external from another party member. When the player is thinking that he needs to press a defensive, he does not need to spend time checking if he already has one active from another party member, like Pain Suppression from a priest, for example. Having this feature lessens amount of overlapped defensives by quite a lot.

<img width="128" height="259" alt="Screenshot 2025-10-18 181944" src="https://github.com/user-attachments/assets/4c477494-efc4-43ba-b263-9a8a1e6b247a" />
<img width="129" height="241" alt="Screenshot 2025-10-18 181951" src="https://github.com/user-attachments/assets/677dbf83-4283-4404-92ca-ad86833db0b2" />
<img width="350" height="250" alt="image" src="https://github.com/user-attachments/assets/96d75aad-1f0a-46ce-9502-91af13306786" />


### The overall design of the party frames

Pretty much anything that makes you specifically react by using abilities on a certain player should be visible on the party frames. If the action is on the party member's health or related status, the eyes should be on the party member's unit frame, not on the action bars or other cooldown tracking widgets.

The party frame indicates whether or not you can dispel a debuff on the target (you have the ability and it is not on cooldown):

<img width="117" height="125" alt="image" src="https://github.com/user-attachments/assets/1be46700-983b-4b72-9e8e-a2847d0d783d" />

When your dispel is on cooldown, the debuffs are still visible but you can see from the health bar colour that you can't do anything about them:

<img width="116" height="116" alt="image" src="https://github.com/user-attachments/assets/5c8c8d59-6b37-40df-a721-1f05835fdb0b" />

The health bar colouring is part of the unit frame modification. Solution for users of other unit frames is just to show a rectangle that you can configure in size and colour as you like. The default setting is a small rectangle on the bottom right corner of the unit frame:

<img width="39" height="38" alt="image" src="https://github.com/user-attachments/assets/78b32a00-6136-4f2e-87a1-2dbc862cbdd3" />

The party frames show any incoming enemy spells so that anybody who can help knows about it and can react:

<img width="111" height="116" alt="image" src="https://github.com/user-attachments/assets/6969fa25-ca11-4451-8993-6c6c651a8288" />

The party member's defensive cooldowns (and only them) are clearly visible next to the party unit frame, so that it is possible to plan who needs an external when the next damage event happens:

<img width="232" height="582" alt="Screenshot 2025-10-18 182313" src="https://github.com/user-attachments/assets/c43153de-5b55-4887-9d73-99b35863b7fa" />

## The Conclusion

The goal was to make combat user interface for World of Warcraft that looks clean and professional, while making high-end dungeon content fun and intuitive to do. I wanted to create something that I would enjoy myself, while also helping my friends join me in the game I like to play. Most of my friends decided not to play, so I instead doubled down on the features and ease of use to get random strangers to like the design. After all, Demokratia has more power when more people believe in it and use it.

The primary design pattern in Demokratia was "keep your eyes where the action is", and I think it has lead to a good result. For example, all the progress in the nameplate layout development was driven by the need to make all necessary information fit in the area of action, and have it visible all the time. The layout ended up being, in my opinion, revolutionary good. The clever design of the nameplate minimizes them overlapping with each other when stacking, and that makes the gameplay feel really good, because you can see everything.

The nameplate "Adventure Guide" is logical and intuitive. You gather the information about the enemies by fighting them, and as the you see spells being cast, their icons are added to the nameplate, possibly along with the indicator for interruptible spells.

The interrupt, stop and silence scheduler is a completely new design that I have never seen anywhere. I think it is very intuitive to use. You just need to understand what a focus target is and the system takes you from there, starting simply with a highlighted nameplate and a suggestion to "FOCUS". No need for any special macros or anything like that, you just need to focus a target. Demokratia can do pretty much everything one needs to coordinate crowd-control and interrupts, and it also teaches people to do those things by making indicators for those things fit the user interface seamlessly. And if you do not need the full automatic assignment system, you can just use the parts you need, like for example assigning target markers and scheduling interrupts on a target. Basically, you could use a bunch of other ad-hoc solutions (if they even exist), or you could just Demokratia and have everything you need in a neat package.

The project has been in development since Dragonflight, and it has brought great enjoyment to me. I hope everyone enjoys it like I do.

### What about Midnight?

I believe Demokratia is dead on arrival for Midnight. (EDIT: [A New Hope](A New Hope)) The addon programming interface changes are likely to prevent much of the functionality from working. However the ideals of Demokratia can live on. I vehemently believe that Demokratia is a very strong design, and The Watcher should take note and copy it, if not all, at least parts of it. Or his competitors. Some say it is too strong. They do. Some say think they don't like it. To them I say: "You think you don't, but you do."

Some people say they want all user interface nuked to hell, because they long for a simpler game. Sure, if the UI is simplified so that you cannot see much, the gameplay has to be simplified as well. My opinion about this is that if the game is made simpler, you can still have a decent user interface to go with it. There is no need to force the simple gameplay by making the player effectively blind.

Another thing I have heard is that you do not need to have all this information shown in the game, because you can just look the stuff up before playing. Well, first of all, that is gatekeeping new players for absolute no reason, because they will have no idea where to look up these things. Secondly, look up how? You mean, first make somebody else play the game, generate maps with enemies put on them, and then publish the data that you can view at your leisure. The spell data that is gathered the same way as Demokratia does it for its own usage. And let's be real here, it is not 5 people in a dungeon group looking up the stuff in advance, it is very likely that one person does the work and then the rest get carried by the one person arranging everything and telling everything, essentially acting as volunteer slave labour. Sure, World of Warcraft is a wonderful game where you can achieve things together, but sadly most of the time it feels like the "together" part is quite a narrow slice of the whole pie. Having access to less information in-game will affect the most skilled teams full of people who prepare adequately the least, and the least skilled groups will be affected the most. In general, it is the burden of the tank to make runs go smoothly. I'd wager that the tanks will have a lot more burden now that people in their groups have less of a grasp what is actually going on. More burden probably leads to less tanks. And the game does not have too many tanks to begin with.

Then there is the idea that you do not need to have stuff visible in the user interface, hence you shouldn't. You can see that an enemy is a caster from the casts, and then you remember it. To that I say this: Some people would not even need to go to school as they are so intelligent that they just learn everything as they go. Yet everyone goes to school, because most people need it to actually keep learning. For the common good it is better to have intuitive interface that shows things you could miss if you already did not know about them and guides the players to do stuff they did not know to do.

### What about Classic?

Stay tuned.

### A message to The Watcher

I have seen the Midnight Alpha UI, and I find my lack of faith disturbing. I think we should join Forces, and rule the Twisting Nether together as father and son.

<img width="280" height="160" alt="vaderfatherandson" src="https://github.com/user-attachments/assets/ad483d1d-26c9-46e8-b775-788dad980b06" />

You can decide which one you are.

***

Next, [>The Options](The-Options)