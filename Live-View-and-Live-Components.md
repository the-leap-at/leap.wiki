## Experiment 3
https://github.com/the-leap-at/leap/tree/ed59421b367a1b6d0adf34d459d383ae313a680c

- only one top-level live_view
  - would act more like a router
  - rendering the proper container components

- there are 3 types of components
  1. container
    - responsible with page layout
    - providing the initial state for the main components
  2. main
    - those are components that have a defined `State` struct that is changed through mutations
    - they will behave mostly like the live_view in the **Experiment 2**
    - they have subcomponents for which they provide the state
  3. shared
    - components that are used by many main components
    - the main component should provide the state

### Conclusion
#### `+`
- SPA - no page refresh
#### `-`



## Experiment 2
https://github.com/the-leap-at/leap/tree/a9e53aac1bf8c0988d918cb0496e3239baf21ec8

- the live_view holds the state as a `State` struct
- the live_view passes the state to the components
- never hold state for lists of models. 
  - eg. a list of posts, should have their own post live_view that holds the state for a post 
- components may hold some state that is not relevant to the generic state. Eg. show/hide a field
- the State is changed only through Mutations. 
  - the live_view has Mutations module. 
  - those functions are called by the components by sending messages to the live_view process

### Conclusion
#### `+`
- lightweight components, easy to reason about
#### `-`
- will result in pages with many live_views
  - many processes and many WS connections
  - hard to debug
  - eg. list of posts that have list of comments -> will result in `posts * comments` number of processes

## Experiment 1
https://github.com/the-leap-at/leap/tree/33fad29b47a1d1fa93dbfa4199b1e3fee5ed6071

- the live_view holds no state. Maybe it will hold user. So may hold some generic state valid for all components
- the live_view should provide the initial state for all subcomponents. But should be temporary
- components have their own state struct
- components should provide initial (maybe also temporary) state for subcomponents
- components have an `action` field in the state
  - this is the last action performed, described as keywords. eg `[post: :update]`. The initial state is `[:init]`
  - the action is passed together with the rest of the assigns to the child components
  - this way we can pattern-match and manipulate only the elements that we want to be changed following an action

### Conclusion
#### `+`
- independent components
#### `-`
- complicated components, reacting differently to the updates of the state of the parent component
- hard to maintain state for each component and relations with the other components state 