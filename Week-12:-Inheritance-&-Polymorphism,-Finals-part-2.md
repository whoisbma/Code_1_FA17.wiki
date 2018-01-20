In class we discussed the concepts of inheritance and polymorphism.

The example here [https://github.com/whoisbma/Code_1_FA17/tree/master/week-12](https://github.com/whoisbma/Code_1_FA17/tree/master/week-12) takes a particle system like we've written before and creates three Particle subclasses that display different shapes to the screen and stores them all in a single Particle parent class ArrayList.

The assignment for this week is to:

- **refine your system diagram and** 
- **submit a new prototype sketch.**

The type of feedback I gave was pretty consistent across most everybody in the class. I'd like your progress to reflect some of that feedback.

## System Diagram v. 2

For the system diagram the main feedback I gave was pretty much aligned with at least one of two things:

- Too general - For some people, the system diagram was very basic, just a few steps that were like "get item", without any explanation of what the item is. This is especially the case if your project relies on a narrative element that hasn't been designed. Try to get more granular. Think about every screen or scene that is presented and break it down into user actions per screen. Get down to the most fundamental level of user actions that would be possible.
- Too linear - For other people, the system diagram pretty much was a straight line or single loop. This is ok to some extent, but in some cases it might be a sign that you haven't gone deep enough thinking about your potential interactions. Even if you're thinking about a largely linear experience, there should be an opportunity for a user to have some variation in the input they provide. Make sure to get as granular as possible.
- Other next steps - If you are making progress on these parts, something that your system diagram could benefit from is sketches that might represent your visual flow in terms of user interface. Another thing would be to translate your system diagram into psuedocode especially as it relates to state and your overall flow.

## Next Prototype Sketch

For most of you I suggested one of a few different things:

1. **Prototype overall flow** - your sketch should cover the WHOLE flow of your piece. This doesn't mean that every scene is really built out, but your sketch should cover the transitions between scenes or states. See this example for an idea on how to manage states and transitions. [https://github.com/whoisbma/Code_1_FA17/tree/master/week-12/stateMachine](https://github.com/whoisbma/Code_1_FA17/tree/master/week-12/stateMachine) - there's also a class based state machine for those of you thinking about state management for different entites - [https://github.com/whoisbma/Code_1_FA17/tree/master/week-12/stateMachine_character](https://github.com/whoisbma/Code_1_FA17/tree/master/week-12/stateMachine_character) 

2. **Prototype visually abstracted interaction** - Some of you have a idea for an interaction, like a game, that relies on some nice visuals or authored content. If this is the case, you should take your interaction and prototype it separately from the visuals. Do "programmer art" and make everything with rectangles, for example, but have the keys function the way you expect. If you wanted to do something in 3d, abstract it down to 2d first. It will help you think about what the actual details of the interaction are. If its a collection mechanic, how do you move in the first place? How do the things that get collected get placed in the scene? Do this stuff in the simplest possible way first as to be able to prototype the essential idea before dealing with content.

If you feel that there's a more direct path ahead of you based on what you've done so far, just go for it. But make sure that I can see your progress in your next submission. Let me know if you have any questions.