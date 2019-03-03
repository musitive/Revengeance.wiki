# Objective and Introduction
Establish testing standards that will allow all built sections of our game to function as intended and to keep function as new features are added to the game.
# Validation
The first way we will assure quality is through a validation of our Project Architecture document. Developers will need to frequently consult the document to ensure the code they are writing follows the requirements laid out in the beginning of the project. The project manager will make sure the requirements document is accurate and up-to-date. If a developer finds ambiguity or challenges with following the requirements doc they will consult with the chief architect and project manager and a revision will be made to said document.
# Areas to Test
* Player movement
* Enemy movement
* Collisions (Player vs Enemy, Player vs Environment, Enemy vs Environment)
* Graphics, Animation, and Sound
# Testing Schedule
Since the scope of our game is quite small, the testing schedule is based on the frequency of our version control actions. Testing of the said areas should happen before and after any attempt to merge the code from two separate team members. Due to our team's unfamiliarity with Unity automated testing my take too much time to implement. All testing will be done manually (play the short game) to avoid this conflict.
# Usability  and Performance Testing
Since all tests will be done by playing the game, we guarantee that the main version of the game will always remain functional and playable. We will also be doing some performance testing, this will be done by making sure that the game performs optimally with lots of objects/enemies in the environment.
# Regression and Integration Testing
Using the following testing Schedule, we double check that the code written by other members are still usable after each commit. This also makes sure that call code produced properly interacts with the previously existing code that may or may not have been written by other members.