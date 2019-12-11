xReducer have a very simple API set. We have a createReducer function, and a set of smaller functions for actions.

### 1. createReducer
Creates a reducer function based on the provided functions. It supports a configuration parameter to customise your store's behaviour.
#### Arguments  
The following arguments are accepted:
* ```functions``` (Object, _required_)
* ```initialState``` (Object, _optional_)
* ```options``` (Object, _optional_, default={})
  * ```reducerName```
  * ```onStateChange```

#### Returns
Function

#### Examples

### 2. stateAction / action
#### Arguments  
The following arguments are accepted:

#### Returns
#### Examples

### 3. func
#### Arguments  
The following arguments are accepted:

#### Returns
#### Examples

### 4. reduxThunk
#### Arguments  
The following arguments are accepted:

#### Returns
#### Examples

***
#### [◀ Terminologies](https://github.com/sreenaths/xreducer/wiki/Terminologies) | [Usage ▶ ](https://github.com/sreenaths/xreducer/wiki/Usage)
