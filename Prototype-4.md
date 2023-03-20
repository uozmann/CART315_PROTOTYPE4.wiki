# Prototype 4: Find the door
## Design hypothesis
Would a 3D space rendered to simulate 2D monochrome vector art gives the same navigation fluidity of a standard 3D scene? 
> In order to test my hypothesis, my goal is to test how well can player recognize artifacts in monochrome. The game is about finding the red door as many times as possible from a different starting position each time. For this, I designed a mechanism where from afar, the objects are rendered in their true colours and forms. Once the player gets in a certain distance to those objects, they all become the same colour, and some objects change their form to repllicate the door, adding more challenges for the player to distinguish the right door to enter. To further evaluate the optimal monochromatic style, I programmed the sun to rotate, thus changing the contrast in the rendering of the monochromatic elements.


## Questions for playtest:
1. How do you find navigating the world when there is only 2 colours?
2. Any issue with distinguishing the objects? If so, what are your solutions to it?
3. Does different times of a day affect your navigation? How? Which time of the day do you prefer?


## Notes from playtest:
**Ally:** Find the door twice, although experienced some minor inconsistency in the navigation (has to re-orient the camera and re-evaluating their position). Suggested that the door can have a little flash to remind players, as its special colour disappear when player gets near, it would be useful to lower down the difficulty level to still have some sort of indication.
> Response to questions:
1. Monochromatic environment tends to add disorientation, and the colour-blending of the door makes it a memory game, as player has to remember which door is the red one.
2. Stated that there is no major issue.
3. During the day the navigation is easier, but at night it also adds a cool effect (more challenge).
 
**Sara:** Likes the colours. Expressed that it is hard to walk around at night, although would see the night environment be a scene in a horror game. Successfully found the door near the end.
> Response to questions:
1. At night it is harder to navigate, at day it is fine. Likes the tree colours that are rendered when the player is far away. 
2. During night time is is hard to distinguish objects. Prefer the night for a horror game. As a solution, proposed that at night, could have a lamp feature. Could have different colours for the ground and game objects just to distinguish the separation.
3. Daytime is easier for navigation.

**Max Alex:** Understood the mechanism right away and found the exit 8 times. Seems to have a very fluid navigation. Suggested that it would be interesting to have the colours react to day cycle instead of distance, as it feels more natural this way. Could add difficulty as we go, as the game gets easy once you familiarize with the environment. Could add punishment when you go to the wrong arch.
> Response to questions:
1. Navigation is good, could adjust colliders (using mesh collider instead of box colliders).
2. Observed that having hard shadows increase difficulty.
3. Doesn't mind which time of the day is the best for navigation, as it has not been a problem.

**Owen:** Seems to have a good navigation. Found the door many times.
> Response to questions:
1. Likes the idea of monochromatic environment, only a bit challenging to distinguish the floor with the rest. 
2. Adding more contrasts could be better. Although the game does not have a big difficulty.
3. Daytime is the best for navigation as well as for preference. 

**Quinn:** things get hard to see at night, tend to move towards less obscure places. Found the door once then decided to explore the empty mountains.
> Response to questions:
1. When objects blend into the same colour, it feels like it adds pressure.
2. The red gate stood out a lot, even tho the colours change, it was clear where player should be going. So did not consider that there is any navigation issue.
3. Prefers the night time. Likes when things blend together, its a vibe.

**Max:** Expressed that at night time, can’t see anything. Thinks the game is about communicating with the colours and how far could the players go without getting lost. Could have a score chart to show different players’ score.
> Response to questions:
1. Navigation is not bad, but collision is not great. Depending on different times of a day, the level of difficulty is different.
3. It is harder to navigate at night, but level of difficulty is not too high.

**Margaret:** found the door twice.
> Response to questions:
1. Thinks navigation is fine, because player has the reference by keeping the eyes on the red door. Objects are easy to spot from a distance.
2. No issue.
3. Likes the night time more, it blends more. Makes it too easy at daytime, although.

**George:** Likes the dynamics. Feels hard see at night. Likes the environment. Thinks it is a nice challenge. Found the door several times as well.
1. Feels 2d, but the game is 3d. It adds challenge.
2. When it is dark, 7/10 difficulty for identifying different objects, but easier to spot the red door. When it is day, identifying different objects is fine.
3. All the times are nice, but the morning and evening with soft light and shadow is the most preferred. 

## Reflection on the result of playtest:
Overall, fortunately none of the player is completely disorientated by the monochrome rendering, meaning that none of the player never bumped into trees and not knowing why they could not move anymore. Their preference of the daytime/night time vary greatly, but in general they all stated that the environment during daytime is easier for navigation, and some explained that it is because during daytime, the ground and the objects are easily differentiable while during night time, it is harder to visualize this separation. Thus, we can conclude that in order to optimize the navigation, one key factor is to give enough contrast to the ground.

Most of the playtesters also expressed that they like the rendering of the objects from afar, which are also in vector art style but not in monochrome (there are pink and green trees, with brown rocks). This suggested having colourful element can enhance the experience of the player, as Quinn said to me, the monochromatic elements can add pressure to the player. I could consider using monochromatic elements to hint at a dangerous situation in games.

Getting back at my hypothesis, from the result of the playtest, I believe a monochromatic vector art style environment is equally navigable as a standard render of a 3D environment as long as the border of different objects can be sensed.

## What did you learn? If you were to continue working on the prototype, what changes would you make?
I learnt that difficulty does not correlates with preference. Some of the playtesters clearly expressed that they prefer the night time even tho it is harder to navigate, because it offers a different mood. In order to design a game that is interesting for the player, I could explore towards providing rare experiences and unordinary game mechanism/aesthethics.   
If I will continue working on the prototype, I would change the following:
1. Make the monochromatic rendering only appear when player gets in a dangerzone (for example when they are in the wrong place/when their hp is low/when there is potential enemy around, etc.).
2. I would adjust the lighting to make it less harsh on noon, and brighter on night, also I would slow down the rotation of the sun, so that players could have enough time exploring both times of the day.
3. I would add threats, so that in their exploration process, players can have varied and exciting dynamics.
