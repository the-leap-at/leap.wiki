- will need to update all below after more experimenting
- the main issue is with preloads. If a page has a question, many answers with many comments and many updates. Even if I use the preload on each component, there will still be n+1
- so I think the live view should provide the initial state, with all needed preloads
- make use of temporary assigns https://hexdocs.pm/phoenix_live_view/Phoenix.LiveView.html#module-dom-patching-and-temporary-assigns


# Concepts

- Live Veiws should not hold any (or too much) logic. They should not call Repo (direct or indirect)
- Live components
  - **top level**
    - should set their own state based on minimal info (eg. id)
    - the top level components does not call code in other components but themselves

  - **nested components**
    - can receive the initial state from top components
    - can call code from other components inside the top-level scope
    