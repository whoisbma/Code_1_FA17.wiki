## Topics

* Final Project meetings
* External data
* CSV, XML, JSON
* Web APIs, API keys, HTTP requests

## Homework

### Finals Part 1

Your task for the final is to design and develop a **creative, robust, interactive system** and both playtest live and document it. Breaking it down:

* **CREATIVE**: Your project should express a core idea, regardless of whether or not it is a purely expressive creative project, or is focused on enabling creativity and expressivity in a user. Your core idea should be well developed, with a strong relationship to the formal elements of your project or your process.

* **ROBUST**:  No bugs. Code is written well. Tolerates edge cases. It should be resilient enough to not break down in some way if its not used in exactly the way that you intended.

* **INTERACTIVE**: Your project should be designed with a potential user in mind - whether its a group of people participating in a motion-reactive installation, an individual in front of a screen playing a game against the computer, or just you yourself using a creative system you developed to produce a series of visual pieces. The project shouldn't be 100% automatic - it should be part of a conversation between your code and a user.

* **SYSTEM**: A system is an organized entity made up of interrelated and interdependent parts. It should be complex enough to allow for emergent possibilities, especially based on user input. You should be mindful of the kinds of loops that are created in your system.
 
This is intentionally broad. The form of your project could be a generative art series, an immersive installation, a 2 player game, a digital toy, a data visualization, a musical tool, an interactive narrative, etc. etc. Your core idea could be anything.

What I need from you for this week:

1. **A description of the CORE IDEA you are interested in. Explain why you're interested in it.**
2. **A description of the FORM you are interested in. Show reference from existing projects.**
3. **What you think you might want your user to FEEL.**
4. **What you think you might want your user to DO.**
5. **Use the above to create a preliminary EXPERIENCE ARC and SYSTEM FLOW diagram.**
6. **A single mechanism prototype sketch (see below).**

An experience arc is a flow of your idealized user emotional journey as they experience your work. How should they feel, and when?

A system flow diagram is trickier. Creating a good one is an art in itself. A good system flow diagram should visually lay out the relationship between user actions and system feedback.

There are lots of established systems out there, but I suggest you follow your own intuition and put something together that makes sense to you. Try googling around for system flow diagrams or system design diagrams or experience design diagrams to see what's out there.

Below is one I just put together for the game I played in class, The Best Amendment. Play the game and follow along in the system diagram. The approach I used was the have the screen flow in grey boxes, player action in yellow diamonds, system actions in purple circles, and some variable checks and other misc information in the black rounded rectangles. You should be able to download the full size image from here or in the class Files page.

![https://raw.githubusercontent.com/whoisbma/Code_1_FA17/master/misc/The%20Best%20Amendment.png](https://raw.githubusercontent.com/whoisbma/Code_1_FA17/master/misc/The%20Best%20Amendment.png)

These don't have to be perfect; they are your first pass.

Finally, pick one or more mechanisms you've outlined in your systems flow, and prototype them. Write a sketch that encapsulates that behavior. For example, referring to the Best Amendment systems flow, I might prototype:

* the Move and Shoot mechanisms with temporary character art (ellipses on a blank canvas?)
* the screen progression from one to another based on variables like timer and score (maybe using a state machine, similar to how our push button sketches had state?)
* the star requirement increase algorithm (how many stars are required per level?)
* the movement / shooting action storing mechanism (save all positions and fire times to ArrayLists?)

### REFERENCE:

Two good tech art blogs - [http://www.creativeapplications.net](http://www.creativeapplications.net) & [http://prostheticknowledge.tumblr.com](http://prostheticknowledge.tumblr.com)

Every Day the Same Dream: [http://www.molleindustria.org/everydaythesamedream/everydaythesamedream.html](http://www.molleindustria.org/everydaythesamedream/everydaythesamedream.html) 

Electroplankton: 
[https://www.youtube.com/watch?v=ttFoK8BTXM4](https://www.youtube.com/watch?v=ttFoK8BTXM4)

Indiecade: [http://www.indiecade.com/awards_2017](http://www.indiecade.com/awards_2017) 

Also I have a bunch of projects archived here but they are all over the place - [https://www.pinterest.com/whoisbma/art-technology/](https://www.pinterest.com/whoisbma/art-technology/) 

The csv and particle forces code I wrote is on my gist.  

No reading this week. See you on Tuesday

 