Welcome to the patient-care-management-system wiki about this repository's branching strategy!

* Entire project will be managed in this repository.
  * src
    * module1
    * module2
    * module3
    * etc

* Each module will have it's own directory.

* The main branch will be for maintaining code ready for release.
  * Development should not happen on the main branch.

* When working on new module, I will create a new branch.
  * All work for any module will be done in it's own branch.

* Condition for when to merge to main branch:
  1. Entire module passes unit testing before spring deadline.
  2. Sprint tasks that pass unit testing by sprint deadline.
  3. Only thoroughly tested code goes into main branch.

* Sprint tasks not completed by the sprint deadline are moved to next sprint.
 
