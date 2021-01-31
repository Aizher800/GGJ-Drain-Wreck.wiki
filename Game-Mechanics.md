# Game Mechanics
## Player
The play controls the arm of their alien that is reaching down a drain pipe. 
Player movement is limited to the following:
* they can't overlap a path they've already followed. ie. no overlapping their own arm
* the arm has a max speed and length
* the arm takes damage when in contact with an enemy

When hurt by enemies:
* the alien will have the 'hurt' expression
* the hand will flash red

On grabbing the key:
* the alien will have the 'smiling' expression
* a positive sfx will play

Navigation:
* the hand will have a light attached to it, with a radius of 2 metres
* using a barn door/alpha texture we can add a 'foggy' effect to the camera (if time permits)

## Enemies
There is a maximum of 2 enemy types in the game. They are:
* a stationary blob
* a moving mutant swear crabrat

## Obstacles
There is a maximum of 2 obstacle types in the game. They are:
* moveable blocks
* dripping acid

## Objects
The goal of the game is to retrieve the lost object. We are using keys.The alien has lost their bathroom key and has become trapped in the bathroom. To get out they must navigate the labyrinth of pipework to retrieve the key.
The key mechanics are:
* can be grabbed by the 'hand'

## Key Bindings
hold spacebar = grab/release

shift = recoils hand

was keys = movement