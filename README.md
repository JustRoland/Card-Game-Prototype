# Wildcard Protocol #
## Description ## 
This is a prototype build for a game idea that blends FPS and card mechanics.  
Try the game on my [itch.io](https://justroland.itch.io/wildcard-protocol) page!

## Goals ##
* Experiment with game idea
* Fast development (also try AI workflows)
* Create new standalone and reusable systems
 
## Challenges ##
**Design**:  
The mechanics by themselves are interesting and the blend of cards and FPS is quite unique,
however the blend needs to be adjusted to better fit the desired feeling. The most time consuming part was definitely figuring out the game design, and
there is way more to come.

**AI**:  
To speed up development, I have tried for the first time to integrate Claude into my workflow. The idea was to delegate tedious
tasks to the agent. For simple tasks this is useful, however more complicated components require way too much work afterwards to 
be tied into the larger systems in place. I therefore proceeded to use it more as help for planning out systems (eg. in pseudocode or generic descriptions)
and then only delegate the very simple tasks to it. For larger components, the time saved on generating the code was offset by the time needed to shoehorn 
it into the project and fixing errors. 

**Stats System**:  
Any systems I make for my projects are created with reusability in mind. In this project it was the stats system. This allows the manipulation
of a character's stats, either temporarily or indefinitely, by applying effects to their stat component. The difficulty was presented by the way games use
temporary effects. They need to be able to stack, expire, and carry visual feedback. This was achieved by using queries that are added to a specific stat type.
When a stat needs to be read, the Stats Mediator runs through all the added queries of that type and returns the modified value.

**Camera Stacking**:  
To get the card interactions to work, they needed to have a stationary anchor as opposed to turning freely with the player character. This can only be achieved
by having a dedicated camera for the hand and one for the player, and these need to be overlayed on top of each other. Each camera can only see what they are
meant to record, and when layered correctly they give the illusion of being one.
