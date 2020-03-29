### Paths
- paths are real-time saved (with a delay)
- paths can be either in the draft or published state
  - draft paths can be visible only to the author

### Steps
- steps have an `ordering` field that keeps the current number of the step
- ordering numbers should have a unique composed index together with the path_id
  - the unique index should be `DEFFERABLE` in order to be able to switch the ordering of the steps

## Process
- user adds new path
- empty new path record is created with a draft state
- updating the title, content, tags, etc, live updates the schema
- user adds new step to the path
  - empty step record is created, with an ordering number (number of path steps + 1)
  - updating title, URL, content, live updates the schema
  - user can change the ordering number of the step