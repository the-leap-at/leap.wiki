General concepts (to be refined )
- the live_view holds no state. Maybe it will hold user. So may hold some generic state valid for all components
- the live_view should provide the initial state for all subcomponents. But should be temporary
- components have their own state struct
- components should provide initial (maybe also temporary) state for subcomponents
- components have an `action` field in the state
  - this is the last action performed, described as keywords. eg `[post: :update]`. The initial state is `[:init]`
  - the action is passed together with the rest of the assigns to the child components
  - this way we can pattern-match and manipulate only the elements that we want to be changed following an action
- extract repetitive logic in the project_web.ex and use it (same for contexts and schemas)
    