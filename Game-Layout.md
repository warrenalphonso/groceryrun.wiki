We'll have three levels, and each level will have [multiple rooms](https://arcade.academy/examples/sprite_rooms.html). The final level should have a boss battle. 

Each level will end when the player reaches the cashier with enough items. (**TODO**: What are all the items we'll have available? Should they vary with level or room?) Each room within levels could have its own theme, i.e. think of each one as a different aisle in a grocery store: toy aisle, produce aisle, bath aisle, outdoor aisle, gardening aisle, etc. 

**@russo**: If we only have three levels (so only 3 opportunities for player to do stuff outside the platformer before each level), I'm not sure how we can add a good longer term side-quest like the stock market idea. Maybe just some dialogue explaining why the character is shopping for what they're shopping for? ([Response One](#r1)) I think we should have some sort of build-up to the final boss. I wish there was some way we could give the game more of a replay reward so people want to play it again and have fun trying to improve something or try a different storyline. ([Response Two](#r3)) Any way we can do this without creating a lot more levels? Maybe just go home after each room/aisle instead of after each level.([Response Three](#r2))

***

<a name="r1">Response One</a>: The player hears a _buzz_ at the start of each level/stage and a smartphone appears over the screen with a text from "Mom" or something asking you to get item _x_. This could also double as our pause screen or even or TV for news alerts. (Either that or there are intercoms that announce sales to spawn hordes of enemies.)

<a name="r2">Response Two</a>: Let's not get too ambitious. The goal is too polish the game for presentations, not market it. I think this can be easily resolved with some sort of "[New Game Plus](https://en.wikipedia.org/wiki/New_Game_Plus)" mechanic. Each restart the enemies are a bit tougher, a new item is available, and/or bosses might have one extra attack up to three restarts.

<a name="r3">Response Three</a>: I think it's fair to cut the home base from the game at this point.

We should plan to have some cool physics interactions from the start. 
1. Have trampolines at certain locations so players need to use it to get an item at a higher platform. How else can these be useful though? Maybe the player can throw stuff on it? Not sure. 
2. Have crates and carts lying around that the player can push/pull. I was thinking we could do a slope where the player has to get on a cart to go down so that they're immune to enemies as they go down. Maybe a sliding feature so it's harder for them to control their movements if they walk down themselves, so they have a reason to use the cart? Maybe have crates and the player has to create a staircase or something to get to a higher level? They can also be used to push mobs away. 
3. At some point the player comes across some huge pile of crates and they find a hose and blast them down? I just really want to [copy this tutorial](https://arcade.academy/examples/pymunk_box_stacks.html#pymunk-box-stacks). 
4. I think I know how to make flying mobs work with the physics engine. What would make sense within a grocery store though? Drones?
5. Implementing a health-bar type mechanic and making the masks equippable items is a must. This opens that path to having pill-bottle items to recover and gives us a method to incentivize exploring other rooms or combating more difficult zones.
6. I still think the HAZMAT should make you invincible for a while like the [Super Star](https://www.mariowiki.com/Super_Star) from Mario.
7. Regarding environment variety, aside from adding completely unique "departments" (stages) we could add wet floor signs that decrease friction and possibly cause the player to slip. Other obstacles like this could breath a lot of life into the game. Possibly add a janitor enemy that leaves a slippery trail similar to the wet floor?

***

Responses: (In order)
1. Trampolines good. Throwing items at them would be a nice touch.
2. Cart should be a powerhouse that pushes enemies away. I think this would be a good point to have fun with the physics engine of the game. Shopping cart should launch enemies at high velocity but while airborne the enemies cannot hurt you to avoid a ping-pong ball of death. Crates if you want. I have no objections.
3. Go for it.
4. I think flying enemies are a bust. This sounds like it would take as long to make as the rest of the game by the time we (or you) got to them.