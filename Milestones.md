# Milestones

## Schedule
| Date | Task |
|------|------|
| 02-06.10 | Definition of the teams |
| 09-13.10 | Selection of projects (team-leaders register) |
| 13.10	 | First Milestone requirements announced |
| 30.10 | First Milestone deadline (reviews posted: 3.11) |
| 27.11| Second Milestone deadline (reviews posted: 1.12) |
|18.12 | Third Milestone deadline (reviews posted: 21.12) |

## 1-st Milestone
### Time Schedule
1st milestone project done: **Mon 30.10. 23:59**
1st milestone evaluation submitted: **Fri 3. 11. 23:59**
### Requirements
#### Project
* create a project in a Github repository that is publicly accessible (for reading). Choose a short and descriptive name. Create some project wiki to publish other information for your project.
* on the project wiki there will be a project description, a use case diagram and a class diagram for the entity classes. There will be at least two user roles in the use case diagram. Associations between entities will be present in the class diagram.  
* create 4 entity classes for your project.
* create a DAO layer interface (with proper javadoc).
* create the JPA implementation of the DAO classes (CRUD operations are enough for the first checkpoint).
* create unit tests for DAO classes (use in-memory database).
every team member should work with different entities on different parts of the project (e.g. member 1 will create implementation of DAO for entity A, but member 2 will create unit test for entity A). In every class there will  be javadoc @author with the name of the class author. Also you must commit into Git only the changes that you made yourself. If you commit on behalf of somebody else this will not be regarded as his work!
* show that you have been using pull requests in this milestone. The team leader will be responsible of managing pull requests.
* the project will be built using maven, and make sure you have all dependencies correctly configured, so it is possible to build it using just the command line.

#### Review
* You can assign maximum 10 points to the project you are reviewing.
& -3 points if it is not possible to compile the project using “mvn clean install”. You must either make this work or ask the team to fix this ASAP because it’s hard to check the code without this.
* -1 point for each minor occurrence of a team member not contributing enough.
* -1 points for incorrectly implementing equals/hash code.
* -1 points for every minor occurrence of missing methods/tests (e.g. missing important method on a DAO object or a missing test for that method).
* If a team member was not contributing at all, or very little, you should explicitly say this in your evaluation report. Tutor will follow up on this information.
