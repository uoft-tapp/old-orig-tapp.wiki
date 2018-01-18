# TAPP - Breakdown of Backend/Frontend
## app.js
> app/javascript/packs/app.js

Contains the main component for TAPP application.
The constructor of the component makes a call to fetch all the data which is then stored in **appState**, and then renders the RouterInst component.

At the bottom of app.js, this piece of code renders the app under the id of "root".

![renderRoot](https://imageshack.com/a/img922/3521/sWORWQ.png)

## appState.js
> app/javascript/app/appState.js

A class with an immutable object (_data) and methods to manipulate that object.

>Why use Immutable?

The reason TAPP uses Immutable is because the TAPP aplication has an assortment of functions/components that access the data from appState, and that data needs to be protected. One solution was to deep copy the contents of appState however the magnitude of data in TAPP is too large to deep copy efficiently.

### Variables & Functions

**initialState** is an object literal containing fields that manage the state of different components in the application.
**_data** is Immutable container that contains initialState.

**parsePath** is a function that takes a path in **initialState** as an argument and parses it such that it returns a list that Immutable can understand for methods [setIn](https://facebook.github.io/immutable-js/docs/#/setIn) and [getIn](https://facebook.github.io/immutable-js/docs/#/getIn).

![parsePath](https://imageshack.com/a/img922/3637/HAeBlk.png)

**set** is the main setter function used in AppState, it takes a key (property/path) and value as arguments, calls Immutables' inSet method and then notifies listeners for changes in the state.

**tbd: withMutations ... not sure what that does yet**

![setFunction](https://imageshack.com/a/img922/3906/q9ZDIu.png)

**add** is a method to update existing fields in **_data** the notifies listeners for change

**remove** is a method to remove an element in a list in **_data**

### Important Wrapper

This wrapper ties all of appState together and is crucial for getting the data from component to component.

- [getOwnPropertyNames](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getOwnPropertyNames) 
- [getPrototypeOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getPrototypeOf)
- [spreadOperator (...)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator)

Basically, a new instance of AppState is created (appStateInst) and getPrototypeOf returns _"the prototype"_ of that instance. getOwnPropertyNames then retrieves the names of all the methods of that prototype and then the magic happens!
For each function (that is not the constructor), the name of the function is stored as a key in an object called _appState_. 

Now the tricky part, each AppState function is wrapped in a function that checks if the return value of the AppState function is Immutable. If the return value is Immutable, it converts that value to a JS Object.
Therefore, the components work with JS objects but AppState works with Immutable objects.


![magicCode](https://imageshack.com/a/img924/1609/RV1vBX.png)

## TD: Fetching Logic (How database is saved in appstate)
## Database Model vs Front end Model