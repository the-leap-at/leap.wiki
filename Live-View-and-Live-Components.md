# Concepts

- Live Veiws should not hold any (or too much) logic. They should not call Repo (direct or indirect)
- Live components
  - component ids are a concatenation of component module and scheme ids, when a scheme is present
  - **top level**
    - should set their own state based on minimal info (eg. id)
    - the top level components does not call code in other components but themselves

  - **nested components**
    - can receive the initial state from top components
    - can call code from other components inside the top-level scope
    