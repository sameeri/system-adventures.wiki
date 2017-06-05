Saibaba Vinayakaya namaha! Saraswati devi

### Problem

* Given I have a system implemented in flux, how do i translate this system to redux?

Essentially We need to understand flux and we need to understand our current implementation in flux.

We need to understand pain points.

We need to understand why developers are unhappy.

We need to understand what decisions we have made at the point of time and the historic constraints.

### How does redux change the way of thinking about systems than traditional flux?

Watch Dan Abramov's talk.

Essentially describe the system in a functional way.

### How do you represent a system as a function?

Given a system is represented as a function S. 

Given inputs what does the function do, return?

### The behavior of a system

Systems respond to user actions and other events/conditions.

These essentially are indicators to the system that something has occurred.

Signals.

The system has to respond to these signals/events.

It has to act and decide what it should do based on the type of the signal and the current state of the system.

What should a car do when user presses the stop button when in parking mode? -> Stop the engine.

The entire system is designed around questions.

What should the system do when it is in a certain condition and some event has occurred.

Events/Signals/User actions are all pointers to the system to act.

For example, an external event such as another vehicle colliding with the car is also an event.

It is not a user action.

But given something like that happens, the system should act upon it.

Say blow airbags.

### The players of redux

A system c