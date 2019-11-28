Now let's look into some basic terminologies in xReducer that you would see throughout this document.

### Actions
Like in Redux, actions represents specific tasks performed alongside a reducer. But unlike Redux, actions in xReducer are plain javascript functions that you can directly invoke to perform the task. There are no action object that you have to manage or dispatch.

### Action Types
Following are the 3 action types that comes in-build with xReducer. You can also create your own custom types if required.
1. State Actions - Performs a task inside the reducer and manages state.
1. Func Actions - Performs a task outside, for implementing side effects logic without dispatch.
1. Redux Thunk Actions - Performs side effects logic with dispatch (Needs redux-thunk middleware).

### Handlers
They are plain javascript functions, and is executed when the respective action is called by the user. Depending on the action type, they can be executed inside or outside the reducer. While state action handlers are executed inside the reducer, and are a replacement for a switch case in a conventional reducer. Func and reduxThunk action handlers are executed outside the reducer, and provides a place to implement side effects logic.

***
#### [◀ Introduction](https://github.com/sreenaths/xreducer/wiki/Introduction) | [APIs ▶ ](https://github.com/sreenaths/xreducer/wiki/Apis)
