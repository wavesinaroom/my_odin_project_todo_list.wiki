# Cards

Cards are the smallest unit of the application, thus the most likely feature to be developed first. They included the following features and actions. Features should be stored in variables whereas actions should be called as methods. 

## Features
### Title
Titles are the most visible card feature. They can be easily edited by clicking on them and inputting text, such text is stored in a value.
### Description
Text area to be filled by users with as many characters as they want.  
### Due Date
Date type variable that potentially requires date-fns functions implementation. 
### Priority
Ideally priorities are some sort of enumeration implementation that shields itself from user's typos. It's not planned to be a text input interaction to store it but mouse clicking actions instead.
### Notes
Notes are similar to the app description field. However, they are smaller to keep cards size good enough to fit many of them in the screen comfortably.
### Checklists
A checklist is basically an expandable array of boolean values linked to strings. Booleans check the states and strings with them a proper name.
### Card Lists
Cards always belong to lists. They don't need to have a variable that users can change directly since dragging cards from and to different lists will do that change.

## Actions

Actions are functions within card objects that will be represented by a GUI inside each card to start with. Although, a more general panel for modifying cards is also possible 

### Card Creation
A user can create a card by completing one field at least before clicking the creation button. No fields completed and wrong input throw exceptions
### Card Duplication
Cards can be duplicated by clicking on a duplication button. 
### Card Editing
Card fields are always open for editing. They should enable users click on them to edit and click on a button to save changes if clicking away from the field save changes is not possible to implement
### Card Deletion
Card be deleted by hitting the delete button
### Card Dragging
Cards always belong to a list even to the default to-do list when there's no users assignment. That said, users must be able to place cards from an to any available list.
