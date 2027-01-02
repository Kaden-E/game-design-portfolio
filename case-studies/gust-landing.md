# Gust Landing

**[Play now on itch.io](https://kaden-e.itch.io/gust-landing)** · [GollyJam: New Year Edition entry](https://itch.io/jam/gollyjam-1-new-year-edition/rate/5887914) · Free desktop browser game

**My role:** Game concept, design direction and playtesting · **Engine:** Godot 4.5.1 · **Released:** January 2027

Click the game to focus. Aim with **A/D** or the arrow keys, press **Space** for a gust and **R** to retry. Try the first crossing before reading on.

## The first gust is the tutorial

The jam theme was “That Wasn’t Supposed to Happen!” I wanted the surprise to be something the player could use on their very next move.

The opening looks like a game about blowing a balloon towards a dock. Press Space and the whole island recoils instead. Suddenly the player is steering the landing spot. I kept the controls the same for all four crossings and changed what could go wrong: a cloud sneezes, a springy dock throws the basket back up, and a storm puts the windmill to sleep.

## Why the storm needed lightning

A playtester wanted another level. In the first version of the fourth crossing, I watched the cloud roll in and couldn’t tell why the sails stopped. The player had just learned to trust the windmill. Now a working button could look broken.

![A yellow bolt connects a storm cloud to the windmill hub. The Space prompt shows that the sails are asleep.](../media/gust-landing-storm.png)

*Eye of the Storm, crossing four. The bolt lands on the moving hub, not a fixed point on the screen.*

I asked for the cloud to strike the mill. A spark builds, the bolt hits the hub and the sails twitch to a stop. Two seconds later the sails spin up and the Space prompt returns. The timing stayed the same. The player can now see what interrupted their gust, even with the sound off.

The returning playtester liked the revised crossing on Windows. All four crossings, retry and Play Again also passed a scripted keyboard run on itch.io. My next question for a first-time player: when the mill goes quiet, do they watch for the sails to restart or think the game has frozen?

**Credits:** Models and sound effects from GollyGames’ [Low Poly Floating Islands v2.0](https://gollygames.itch.io/low-poly-floating-islands). Typeface: Lilita One by Juan Montoreano. The [game page](https://kaden-e.itch.io/gust-landing) includes the development and AI-use disclosure.
