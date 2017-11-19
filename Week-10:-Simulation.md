## Topics 

* Pong games by Pippin Barr
* Oscillation review
* Physics, easing, `atan2()`
* Vectors
* Conway’s Life, Flocking

## Homework

This is due right before class instead of the night before, since I'm getting this to you a little later than usual.

There's a lot to do here, dedicate some time this weekend.

Example code is up here - go through every example and make sure you understand what's going on: [https://github.com/whoisbma/Code_1_FA17/tree/master/week-10](https://github.com/whoisbma/Code_1_FA17/tree/master/week-10)

### Modify Particle Forces Sketch:

In w10_05_particleForces, create a new function that adds a repelling force, based on the attract force. Hint -you only have to change one line to achieve a repel instead of attract: 

```ofloat angle = atan2(y - pos.y, x - pos.x);```

When you get a repel force, try creating multiple points in the sketch that the particles are repelled by. This means you'll have to call the repel function in the loop many times, like: 

```
p.addAttract(repelPoint1.x, repelPoint1.y);
p.addAttract(repelPoint2.x, repelPoint2.y);
```

And so on. Once you've got that working, try doing the same with attract forces. You might want to create a class to contain certain kinds of forces. You could even create things like walkers or other particle systems that create forces that act on the other particles! Try to get it to a point where what's happening on the screen is visually interesting to you. This means not only changing force locations but also the visualization of the system. Try drawing lines, different shapes, using images, and so on.

### Modify Flocking Sketch:

This code is taken from the Dan Shiffman example built into Processing - [https://github.com/whoisbma/Code_1_FA17/tree/master/week-10/w10_06_flocking](https://github.com/whoisbma/Code_1_FA17/tree/master/week-10/w10_06_flocking)

It isn't all that different from the particle forces code in concept, just more involved. Instead of particles, we have boids, and instead of applying forces based on mouse position or points, each boid creates forces for every other boid within certain constraints. Go through the code, and find where the parameters for avoidance, alignment, and coherence are located.

Change the values until you get an original looking simulation. 

Finally, modify the visuals to make it more interesting looking.

### Research: 

Comment on a project up here [https://www.processing.org/exhibition/](https://www.processing.org/exhibition/) 

Comment on one of these readings here on the Simulation, Abstraction board in Canvas.

* Bret Victor, Up and Down the Ladder of Abstraction - [http://worrydream.com/LadderOfAbstraction/](http://worrydream.com/LadderOfAbstraction/) 
* Nicky Case, Simulating the World in Emoji - [http://ncase.me/simulating/](http://ncase.me/simulating/)

### Reference: 

Check out/watch the following:

Easing motion - [http://easings.net/](http://easings.net/)

Vectors playlist, Daniel Shiffman - [https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ZwSmtE13iJBcoI-r4y7iEc](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ZwSmtE13iJBcoI-r4y7iEc)

Perlin noise playlist (using p5.js, not Processing, but still valid for us) - [https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bgPNQAdxQZpJuJCjeOr7VD](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bgPNQAdxQZpJuJCjeOr7VD)