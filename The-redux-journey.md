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

The entire system has a representation at any point of time. It is in some state. 

Systems respond to user actions and other events/conditions.

These essentially are indicators to the system that something has occurred.

Basically, Signals.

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

### The players of redux: Understanding the vocabulary

Given all this context of a system how does redux see this idea?

The context introduces certain vocabulary.

#### Actions

A system should be able to receive signals. And it will receive signals. 

These signals are called 'actions' in the redux world.

#### Reducers

Given a system receives a signal  -> It should act upon it. It should first inspect what type of a signal has been received and based on the signal it should do something. The blocks of code that do something based on a signal can be simple functions. In the context of redux/js, these functions are called reducers.

Thus for every action, you might have a reducer.

#### Store

The representation of a system at any point of time, its state is termed `store` in redux.


### Implementing a system

#### A Vending machine

##### Understanding 

The first step to implementing a system is to understand it. What signals can a system receive, for each signal how does the system behave, how will the state change.

How does the user interact with the system?

The user is going to ask for a drink

The user is going to cancel his selection

The user is going to see how much money is required

The user is going to put in money

The user is going to receive money back

The user is going to get a drink


function system(){

}

### Implementing the system

To implement this system, we need to write code.

We need a language, say JS.

### Dependencies

Since we have adopted this system of thought, instead of creating our own vocabulary and constructs, we shall depend on redux.

Also, since ES6 has some nice features, we want to use it. But since complete support does not exist for ES6 on all platforms (JS engines), we should transpile code. Transpile it from the future set of ES features to the current set. 

A tool is needed for this job. We have selected babel.

### Specify dependencies

* redux
* babel-cli

### Install dependencies 

Use npm or yarn to install the required dependencies.

### npm scripts

Use the babel cli to create a destination to write transpiled code to, and specify the source to read from.
Also we want to run code. Specify a script to run the store code.

```json
"start": "babel src --out-dir lib && node lib/store.js"
```

We can break apart the two commands in to separate scripts if needed.

### What does redux have?

Create a src folder. Add a store.js

And add this code

```js
pair@pearing-station:[174723]> npm start

> @ start /home/pair/projects/telogical/understandingRedux
> babel src --out-dir lib && node lib/store.js

src/store.js -> lib/store.js
{ __esModule: true,
  createStore: [Function: createStore],
  combineReducers: [Function: combineReducers],
  bindActionCreators: [Function: bindActionCreators],
  applyMiddleware: [Function: applyMiddleware],
  compose: [Function: compose] }

```

### Again, what is redux?

Lets revisit the definition of redux.

redux is a state management facility. It provides concepts. Also it provides us with utilities to realize the concepts.

All the state is contained in a store.


### Create a store, store.js

The first step is to create a store. We can use the function `createStore` to create the store.

Thus inside our store.js, `redux.createStore` is a dependency.

We can selectively import the `createStore`exported method using the `import` statement.

```js
import { createStore } from 'redux';
```

Now we need to use this function. What does the createStore method take? 

What does it return?

How do we know?

There are two ways.

* Read the docs http://redux.js.org/docs/api/createStore.html

* Read the code https://github.com/reactjs/redux/blob/master/src/createStore.js


### Read redux code

Continuously refer and read Redux code. The comments have a lot of information, such as rules, dos, donts and constraints.





