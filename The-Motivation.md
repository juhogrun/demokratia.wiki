For starters, let's see how the world (of Warcraft) looks when you are using the default user interface:

<img width="952" height="523" alt="image" src="https://github.com/user-attachments/assets/efcd34d5-bbd2-4e52-87f9-9205a78f789e" />

You can see the enemy health and on-going casts. There is no indication of enemy cast targets on the nameplates or the party unit frames, but at least you can see the cast target for one enemy from the target of target frame. You also get to see the raid target icon and and the dragon emblem indicating whether the enemy is elite or not. You can't get much information, and all the information you get isn't even useful. More on that later.

Then let's take a look at a competitive player's combat user interface:

<img width="554" height="402" alt="image" src="https://github.com/user-attachments/assets/0f964aa9-f5cc-4c28-b15e-203954dfbf06" />

Now that's different. You get quite a lot of information, and that information is necessary to play at the highest level. Enemy cast targets are shown on the unit frames. A set of cooldown indicators is paired to the party unit frames, and there are also separate cooldown lists for specific spells like interrupts and AOE stops. These cooldown lists are used to coordinate the usage of these spells. If a party member has no defensives available or active, you can see it immediately and apply an external defensive on them when a deadly bolt is about to land on them, which happening you also see from the party frames. Also, somebody can watch the interrupt and crowd control cooldown lists and call out in voice comms who should be using the next spell in those categories. The nameplates are coloured according to mob type to make it easier to see which type of enemies you are fighting. However, the design could be a lot better. For example, there is an insane amount of overlap on the nameplate section of the screen, and therefore it is quite hard to see what is actually going on. It is hard to see even the colours of the nameplates.

To find out more information about the enemies in the dungeon one could think that they should refer to _the Adventure Guide_:
<img width="386" height="232" alt="image" src="https://github.com/user-attachments/assets/52b21f12-fb95-4984-a92d-15ca514206fd" />
<img width="219" height="234" alt="image" src="https://github.com/user-attachments/assets/93b9a8ea-03a9-4672-851e-a0e31f5b61e7" />

The Adventure Guide, however, has no information about the enemies in the dungeon, except for the bosses.

## Analysis

The default user interface shows pretty much no useful information, leaving the player totally stranded in the sea of game mechanics. A beginner has zero chance of understanding what is going on in an end game dungeon, or what they should or could do. The enemies are just a swarm of red name plates, and then you die to an ability you never knew existed or was targeted at you.

To play high-end content, you obviously need a lot more than the default user interface provides. The players are resorting to plethora of different, separate solutions mashed together to overcome the challenges the game poses at them. The result of this is an user interface that is, quite frankly, an abomination you could not ship to paying customers.

Combat in high-end dungeons primarily consists of
* Gathering "the pull" of enemies based on their abilities and the group's capabilities to counteract them.
* Interrupting or stopping all spells to avoid the party getting killed. There are basically no interruptible spells that can be let through unless the target is prepared to press a defensive ability to soak it.
* Doing damage to the enemies prioritizing either the highest health one, or the one that is so dangerous that it needs to die before it kills the group.
* Healing the damage done to the party, reacting to the casts that slip through while also healing through the scripted mechanics.
* Using defensives to live through the casts that slip through as well as the scripted mechanics. Also giving external defensives to those who need it.
* Dispelling the party and the enemies.

Ideally the user interface should nudge the player towards doing these tasks correctly. 

## The Solution

First of all, let's start with the pull. To make informed decisions about it, one needs to know the capabilities of the enemies. Very often people use nameplate modifications which identify different mobs with different colours, but which really do not tell much about what the mobs actually do. Additionally, people just follow pre-planned routes downloaded from the internet, without really knowing why things are done as they are.

This is a natural state of affairs considering the game does not provide anything to help with the task of enemy identification, apart from their names and the "elite" insignia on certain mobs. However, that does not need to be the case. Let's identify things that matter when choosing the group of enemies to pull together:
* Can the enemy be crowd-controlled using stuns and such?
* Which spells does the enemy cast? (Interruptible or not.)
* Does the enemy have interruptible spells?
* How often does the enemy cast the spells? How long until the first cast of the spells from the pull?

It turn out all of these can be algorithmically determined, without any need for extra maintenance. 

In general, lieutenant and boss enemies cannot be crowd-controlled. Thus identifying those and separating them from other enemies is enough to help the player identify which mobs can or cannot be crowd-controlled.

The spells and the timing of those can be determined in run time and put into an database for future use. Alternatively, the game can use the values from its internal database to provide the same information. As Demokratia has no access to the game's internal database regarding these values, it uses the former approach.

This information about enemies can then be presented on the nameplate:

<img width="1583" height="1218" alt="image" src="https://github.com/user-attachments/assets/683a350e-a688-47de-9e22-e7ff25f6afd7" />

***
[>The Multitude of Features](The-Multitude-of-Features)