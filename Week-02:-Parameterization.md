## Topics

* Drawing, incrementing, calculating
* Functions to package ideas, encapsulation, scope, arguments/parameters
* Fill/stroke
* Function overloading (G, GA, RGB, RGBA, hex, color type)
* Additional drawing functions 
* Debugging
* `void` functions
* Moving the pen vs. moving the canvas - translation, rotation
* Binary, base10/base8/base4/base2 counting

## Homework

### Code

The homework this week is to **create an interactive scene** using the techniques we learned in class. Post your code directly into the submission text area.

A key word here is "interactive" - this means that your program should respond to user input in some way. I suggest using mouseX and mouseY to affect something like color or position of something in your code, but have a look in the Processing reference page for more ways to get user input, like key presses.

As far as what encompasses a "scene" - I'll leave this up to you.

Reference code is here: [https://github.com/whoisbma/Code_1_FA17/tree/master/week-02](https://github.com/whoisbma/Code_1_FA17/tree/master/week-02)

There are a few other goals to hit for this to be complete:

**Encapsulate your code into functions** - just as we made a function to encapsulate our face drawing, start to break down what the components of your scene are, and break them into separate functions. If you drew some kind of abstract landscape, maybe your functions would be `drawHorizon()`, `drawMountains()`, `drawCityScape()`. If you made a robot, maybe you would encapsulate your face into different features - `drawHead()`, `drawBody()`, etc. Maybe then you would encapsulate all of this into a single function, called `drawRobot()`.

**Parameterize your functions** - give your functions arguments. instead of just having `drawEyes()`, you might want to have the function take two arguments that position the eyes around a center x, y point - `drawEyes(200,200)`. Maybe you want even more arguments that would change the size of the eyes - `drawEyes(200,200,10)`. Maybe you could have more arguments that would indicate the color of the eyes - this could be something like `drawEyes(200,200,10,255,0,0)` - x, y, size, R, G, B. Pass those arguments into the body of the function to have them modify what you are drawing.

**Parameterize the rest of the program** - similarly, identify what the other "things" are in the sketch and make sure they have named variables. Instead of an `ellipse(200, 100, 50, 50)` for a moon, give it variables to draw with instead. `ellipse(moonPosX, moonPosY, moonSize, moonSize)` for example.

As for translation and rotation, all I ask for this week is that you experiment with it a little bit. We haven't covered all of the topic so incorporating it into your scene might prove a little difficult.

Watch the following video: [Functions Basics](https://www.youtube.com/watch?v=zBo2D3Myo6Q)

As before, if you are having trouble, post to the discussion board.

### Reading

FORM+CODE chapter 2, located in the Files page. Post comments to the Discussion board.