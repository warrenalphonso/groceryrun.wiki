## Planning levels

We'll have three levels, and each level will have [multiple rooms](https://arcade.academy/examples/sprite_rooms.html). The final level should have a boss battle. 

The player hears a _buzz_ at the start of each level/stage and a smartphone appears over the screen with a text from "Mom" or something asking you to get item _x_. This could also double as our pause screen. (Either that or there are intercoms that announce sales to spawn hordes of enemies.)

Each level will end when the player reaches the cashier with enough items. (**@russo**: What are all the items we'll have available? Should they vary with level or room?) Each room within levels could have its own theme, i.e. think of each one as a different aisle in a grocery store: toy aisle, produce aisle, bath aisle, outdoor aisle, gardening aisle, etc. 

Boss battle idea: There's an intercom announcement about Black Friday and like 20 customer fall in from the ceiling into a pit (player is outside of pit), they're all running back and forth, and as they collide they merge into a slowly growing shopper until it's huge. We can do a lot more animations for this one giant like attack moves and whatnot. 

> BTW, how will we build levels? I think we should do each room in each level in a separate Tiled Map Editor file. Probably best to just hop on Discord one day and share screens on one computer to do it. 

## Enemies 

It'll probably be best if we plan enemy functionality and then design levels to take advantage of unique movements/attacks. I'm guessing I'll be able to implement things like line-of-sight attacks (especially shooting in a straight line at the player), running up to the player if they're on the same platform (but not sure if I can do much else in terms of pathing, getting enemies to jump onto platforms to chase players seems complicated), any other ideas on interesting movement/attack themes for enemies? 

We can also do same theme for each particular enemy or if we're not doing specific animations for movements/attacks, I can have all movements/attacks apply to any enemy and we just pick which ones we want for each placed enemy. 

- Fatman: 
  - Walks very slowly toward player, on his platform, and can sneeze at them vis line-of-sight. 
- Karen: 
  - Walks back and forth on her platform (too focused on her phone to notice player). 
- Employee: 
  - Runs after player quickly. Only on floors?
- Janitor: 
  - Leaves a slippery trail  around the area he patrols. 
  - Remember to place a "Wet floor" sign near him. 

## Game mechanics 

We should plan to have some cool physics interactions from the start. 

- Have trampolines at certain locations so players need to use it to get an item at a higher platform. How else can these be useful though? Maybe the player can throw stuff on it? Not sure. 
- Have crates and carts lying around that the player can push/pull. 
  - Carts: We could do a slope where the player has to get on a cart to go down and the cart pushes enemies away. Shopping cart should launch enemies at high velocity but while airborne the enemies cannot hurt you to avoid a ping-pong ball of death. 
  - Crates: The player has to create a staircase or something to get to a higher level? They can also be used to push mobs away. At some point the player comes across some huge pile of crates and they find a hose and blast them down? I just really want to [copy this tutorial](https://arcade.academy/examples/pymunk_box_stacks.html#pymunk-box-stacks). 
- Implementing a health-bar type mechanic and making the masks equippable items is a must. This opens that path to having pill bottle items to recover and gives us a method to incentivize exploring other rooms or combating more difficult zones.
  - Pill bottles increase health bar, masks upgrade shields, except now we've only got no mask, N-95 mask, and gas mask as more permanent upgrades. **@russo**: Will the mask shields still be one-hit to destroy or should they be like an extra health bar? Anything more than one-hit means we've got to make enemies a lot harder to avoid. 
- The HAZMAT should make you invincible for a while like the [Super Star](https://www.mariowiki.com/Super_Star) from Mario.