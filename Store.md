### using difineStore() using we will create the store
1. unique name (consider as id using the pinia will identify the store) --> it is considering as first argument.
* Second argument: a Setup function or an Options object.
> Option Stores:
* Similar to Vue's Options API, we can also pass an Options Object with state, actions, and getters properties.
* state-> data
* actions-> methods
* getters-> computed.
> Setup Stores:(more flexible and powerful.)
* Similar to the Vue Composition API's [setup function], we can pass in a function that defines reactive properties and methods and returns an object with the properties and methods we want to expose.
* ref()s become state properties
* computed()s become getters
* function()s become actions
> StoreToRef:(Destructuring from store)
* In order to extract properties from the store while keeping its reactivity, you need to use storeToRefs(). It will create refs for every reactive property. This is useful when you are only using state from the store but not calling any action.





