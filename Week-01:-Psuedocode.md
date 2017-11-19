## Topics:

* What is code, what is programming
* The computer and the programmer exercise
* Process art, early computer artists
* Pseudocode
* Storing values and operating on values - variables and functions
* Processing IDE, console
* Basic arithmetic
* `Mouse` and `width`/`height` system variables

## Homework

Go to [https://processing.org/reference/](https://processing.org/reference/) and find a drawing function to experiment with. Look for the 2D Primitives section. Try using them and see what happens.

Imagine something visual you'd like to do in Processing. You can think about the Sol Lewitt/Vera Molnar or Islamic tile art drawings that we were used for our computer/programmer exercise. Write down some psuedocode instructions, step by step, in comments in your code. Then, underneath your psuedocode, try writing actual code to make it happen. 

Read Chapter 1 of FORM + CODE, found in the Files section of the class Canvas. Post your comments in the corresponding Discussion session of canvas. 

Watch the following videos:

[Introduction - Processing Tutorial](https://www.youtube.com/watch?v=2VLaIr5Ckbs)

[What is a variable?](https://www.youtube.com/watch?v=tHYis-DP0oU)

[How and why should you learn programming? - Processing Tutorial](https://youtu.be/qUVWM2Q4vAU)

[What is programming? - Processing Tutorial](https://youtu.be/AImF__7FyzM)

[What are some programming languages? - Processing Tutorial](https://youtu.be/ktacm_VaF08)

When you get errors in your code, document them - write down what they say and try to guess what the error means. When it doesn't give you an error, but it doesn't give you what you think will happen, write that down as well. Post this documentation in the assignment field.

Paste your code and comments directly into the assignment body area.

This is due midnight before next class!

EDIT:

There's been some confusion expressed about the pseudocode part of the homework. If I was to imagine making a Sol Lewitt type wall drawing, my pseudocode might look something like this:

```
// start with a rectangular shaped canvas, 1000 by 600 pixels.
// draw a single line from the middle of the canvas to the upper left corner
// move down half of the canvas height and draw another line, straight across to the right edge of the canvas
```
and so on.

The actual code part might look something like this: 

```
void setup() {
  size(1000, 600);
}

void draw() {
  line(width/2, height/2, 0, 0);
  line(0, height/2, width/2, height/2);
}
```