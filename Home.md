# Welcome to the PythonGame wiki!

<a href="https://imgur.com/r1v9zCi"><img src="https://i.imgur.com/r1v9zCi.png" title="source: imgur.com" /></a>
# Game Design
###  At the beginning of the game, the payer starts his adventure in the middle of a city. 
###  At that point, he has to roam through the 6 different maps in order to find a way to win the game:

<a href="https://imgur.com/mPnrVxl"><img src="https://i.imgur.com/mPnrVxl.png" title="source: imgur.com" /></a>
###  By first entering the northside castle, the player will find an NPC who gives him the quest that he needs to complete in order to win the game.

<a href="https://imgur.com/ERsDnJq"><img src="https://i.imgur.com/ERsDnJq.png" title="source: imgur.com" /></a>
# How the code works:
###  Game engine:
 For this project, I used an open source framework called Cocos2D which utilizes Python 3.7
###  Map editor:
To create the maps, I used a map editor called Tiled, which makes it a lot easier to implement maps, and to add colliders to our python game.
# The main menu: 

<a href="https://imgur.com/nDRuT2w"><img src="https://i.imgur.com/nDRuT2w.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/TR6DZ0t"><img src="https://i.imgur.com/TR6DZ0t.png" title="source: imgur.com" /></a>
### - The Player class is a Sprite type , and is used for the main player.

<a href="https://imgur.com/zTSdr4q"><img src="https://i.imgur.com/zTSdr4q.png" title="source: imgur.com" /></a>

For its arguments, we see it has a collision_handler (this is the one who tells it where it can and can not move on each map) and a variable ’a’. We use ’a’ as an indicator  of where the player’s default possition must be on the current map.
- 1 -> Left side
- 2 -> Bottom side
- 3 -> Top side
- 4 -> Right side
- None -> Center
# The "update" Function

<a href="https://imgur.com/9J0IzZt"><img src="https://i.imgur.com/9J0IzZt.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/xF1NehG"><img src="https://i.imgur.com/xF1NehG.png" title="source: imgur.com" /></a>
## Video Presentation: https://www.youtube.com/watch?v=r0EnrH0K0EY&feature=youtu.be&ab_channel=-Chipy