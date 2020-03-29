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
- empty new path record is created 
  - with a draft state
  - creates an association with a question, if question id is present
- if the path already exists, change its state to draft
- updating the title, content, tags, etc, live updates the schema
- user adds new step to the path
  - empty step record is created, with an ordering number (number of path steps + 1)
  - updating title, URL, content, live updates the schema
  - user can change the ordering number of the step
- user can publish the path
  - before changing the path state to `publised`
    - make a changeset validation for the path and each step
    - if there are any errors highlight them and do not publish

# Real-time save
## Advantages
- user changes are captured (also disadvantage, see below)
- does not have to deal with nested schema updates
- way more flexible in editing steps, adding new ones, 
- components can work in isolation, they do not depend (that much) on each-other. Eg. add, update steps independently of the path
## Disadvantages
- user changes are captured. Old content is lost
- losing database validations. This is big :(. Eg. non-empty title 
## Conclusion
- there are ways of overcoming the disadvantages but beyond the MVP scope