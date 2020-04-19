General concepts (to be refined )
- the live_view holds no state. Maybe it will hold user. So may hold some generic state valid for all components
- the live_view should provide the initial state for all subcomponents. But should be temporary
- components have their own state struct
- components should provide initial (maybe also temporary) state for subcomponents
- extract repetitive logic in the project_web.ex and use it (same for contexts and schemas)
    