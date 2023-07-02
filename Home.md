# Logical Additions wiki
Here I'll go more in-depth on how the parts work "behind the curtains"

### components file
The "components.succ" file holds the data of a part's shape and appearance.

For example, the 8bit memory:
  - The column attribute tells the game in what column to put the part. The vanilla columns are: Input Logic Output Miscellaneous. If you type something that isn't any of those, the game will create a new column with the name you put in.
  - The category attribute tells the game in what category in a column to put the part (like the Surface Input and Panel Input categories for the Input column). You can either put the name of a category already existing in the column you chose, or another name, and it will create a new category in the column

This wiki is WIP, if you have modding questions, ask them on the Logic World discord or forums. 
