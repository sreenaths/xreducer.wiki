**xReducer** provides you with an intuitive API to **Create Redux Reducers** without switch statements or action objects.  
In short less boilerplate, and more fun!

### Why Do I Need This?
Redux is an awesome library, no doubt about that. But it makes us write a lot of boilerplate code - Action objects, action creators, switch statements..., and other repeating code while connecting the UI components to a Store.

xReducer helps you avoid some of the boilerplate, and create reducers from a set of simple functions / handlers or  actions!?

### Architecture
Underlying architecture of xReducer is pretty simple.

It provides a **createReducer** function that accepts a map of functions as argument. These functions would be converted into respective actions, and would be provided to the user via reducer.getActions function when needed.

**In place of a reducer switch case we now have a handler function!**

### Under The Hood
Under the hood we use Redux! 
 
xReducer is just a set of javascript functions to create a Redux reducer, and have literally zero hard dependencies! So you can right away use it in any Redux project along with existing reducers. No migration is required!

By wrapping Redux we get to leverage its mature architecture, whilst also being able to support the amazing tooling that has formed around it. For example, we support the Redux Dev Tools Extension out of the box.

***
#### [◀ Home](https://github.com/sreenaths/xreducer/wiki) | [Terminologies ▶ ](https://github.com/sreenaths/xreducer/wiki/Terminologies)
