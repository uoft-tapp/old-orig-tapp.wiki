# TAPP - Breakdown of Backend
***
## APP 
### app.js
> app/javascript/packs/app.js

Contains the main component for TAPP application.
The constructor of the component makes a call to fetch all the data which is then stored in **appState**, and then renders the RouterInst component.

![renderRoot](https://imageshack.com/a/img922/3521/sWORWQ.png)
At the bottom of app.js, this piece of code renders the app under the id of "root".


### appState.js
> app/javascript/app/appState.js

A class with an immutable object (_data) and methods to manipulate that object.

>Why use Immutable?

The reason TAPP uses Immutable is because the TAPP aplication has an assortment of functions/components that access the data from appState, and that data needs to be protected. One solution was to deep copy the contents of appState however the magnitude of data in TAPP is too large to deep copy efficiently.

> Variables

initialState is an object literal containing fields that manage the state of different components in the application.



 
