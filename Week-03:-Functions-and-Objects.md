## Topics 

* Coordinate system review, scaling
* Function encapsulation review
* Pure functions or side effects
* Complex data types
* `scale`, `PushMatrix()`, `popMatrix()`
* Github/Gist/Git refresher
* Hexadecimal, base 16
* Color() function vs. color data type 
* Functions and return types, functions that return objects
* Drawing images, accessing the PImage’s fields and methods, PImage object as complex data type

## Homework

No class next week apparently, so this is due on the 27th.

Examples: [https://github.com/whoisbma/Code_1_FA17/tree/master/week-03](https://github.com/whoisbma/Code_1_FA17/tree/master/week-03)

Gists I made from my in-class examples: [https://gist.github.com/whoisbma](https://gist.github.com/whoisbma)

Remember to make use of tutoring, and post to the troubleshooting discussion board with any questions!

**Homework overview**

* use `pushMatrix()` / `popMatrix()`, `color` / `color()`, and `PImage` / `loadImage()` / `image()`
* research and experiment with functions
* write pseudocode for the fields and methods for a hypothetical object
* read FORM+CODE 3 and post your comments to FORM + CODE chapter 3 discussion

**PART 1 - SCENE UPDATE**

1. Take your previous scene from the last homework, and modify it to use `pushMatrix()` and `popMatrix()`, `color` and `color()`, and `PImage`. You can also make a new scene altogether if you like.
2. For `pushMatrix()` and `popMatrix()`, the simplest reason you might use this would be to create an object rotating on its own axis in the scene. Maybe a star in the sky? Something else?
3. For `color` and `color()`, at least once use a color data type in a `fill()` or `stroke()` function, instead of supplying RGB values directly. 
4. For `PImage`, you can replace elements from your scene with images, or add new ones.
5. Post a link to your code on either gist or github in the canvas submission body. If you're using gist, also upload any images you used in your code so I can use them, since gist won't let you upload images.

**PART 2 - FUNCTIONS**

1. Go to [https://processing.org/reference/](https://processing.org/reference/) - find 5 functions there that return values, and 5 functions that are side effect functions only (functions that return nothing).  Note what they do, and if they take any arguments. You may have to search for a while - look for the key word "returns."
2. Get the code working from the examples for each one. Describe what the functions you found do in in the submission body in Canvas.
3. Watch: [https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ajGB2OI3hl5DZsD1Fw1WzR](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ajGB2OI3hl5DZsD1Fw1WzR) 

**PART 3 - OBJECTS**

Yesterday we talked about a hypothetical Mario object that has both fields (variables) and methods (functions). If we were to list them out, they might be something like:

**Fields (i.e. object variables):**

* float x - Mario has a position on the screen right? so we need an x and y.
* float y
* boolean facingRight - which direction to face? We could set right to be true, left to be false
* boolean isBig - is Mario big or small? true or false?
* boolean gotFireFlower - did Mario touch the fire flower and can shoot fire?
* boolean isInvincible - is Mario currently invincible from grabbing the star?

**Methods (i.e. object functions):**

* jump()
* shootFire()
* swim()
* duck()

So - take this approach, and imagine some object from a game or in the world. Is it a household object? A book? A bike? A coffee machine?

Next, break down how a computer might represent it in terms of fields and methods as a complex data object. Ask yourself - what are its variables - does it have a position? some kind of state? a color? - and what does it DO? Does it move? Does it make coffee? (please have it make me some coffee)

Finally, write out the list of fields and methods, like I just did for Mario, for your hypothetical object in the assignment submission in canvas.