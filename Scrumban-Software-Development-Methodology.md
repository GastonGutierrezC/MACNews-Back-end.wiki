#  Planning Phase

## Creation of the Product Backlog

In Scrumban, the backlog is not managed with closed sprints, but is fluid. A “Replenishment” rule is used where new tasks are added to the backlog according to the team's capacity.

The product backlog is a prioritized list of features, enhancements and requirements essential to the development of the application. Its purpose is to provide a clear view of the elements to be developed in each iteration. The key elements of the backlog are detailed below:

**Technical Infrastructure**

* Data security 
* Flow of interaction with AI
* Web application architecture
* Application mock-ups
* Database design

**User Registration and Roles**

* User Registration
* Assignment of Roles
* Application to become a journalist
* Review and Approval of journalists with IA

**Journalists' channels**

* Creation of the Journalist Channel
* Follow-up of journalists' channels 

**Publication of News**

* News creation
* Validation of the news with journalistic ethics with IA
* Follow-up of views publications
* News elimination

**Personalized news recommendations**

* Personalized recommendations with AI
* Intelligent news search
* News and channel filtering

**Metrics analysis**

* Visualization of News Statistics with AI
* News trending in post comments with AI

**Post comments**

* Commenting on news in journalists' channels
* Comment moderation

## Just In Time Prioritization (JIT)

Tasks are prioritized only when necessary, avoiding planning waste.

**Prioritization Criteria**

Before deciding which tasks will be taken in each iteration, define the criteria by which you will prioritize the user stories.

* User impact → Is it a critical functionality for the main flow?

* Dependencies → Does it need another story to be finished first?

* Effort required → Is it a small, quick task or a large story that requires more planning?

* Technical feasibility → Are there technical obstacles that make implementation difficult?

* The Project will use the following when prioritizing a task: Urgent, High, Normal, Low.

**Definition of Work in Progress Limit (WIP) : **

A maximum number of simultaneously running tasks is set to avoid overload.

in each column in my kanban dashboard will have the following limits: 

* To Do: No task limit
* Sprint Backlog: A maximum of 10 tasks
* In Progress: A maximum of 2 tasks
* Testing: A maximum of 2 tasks
* Blocked: No task limit
* Done: No task limit

## Execution and Development Phase

**Duration of Sprints**

Each Sprint will have a duration of two weeks.

The following columns will be used for the continuous workflow: 

* To Do: For the general tasks that are planned to be performed for each main functionality.
* Sprint Backlog: The tasks that will be taken during the development Sprint.
* In Progress: The tasks that are in progress and are being performed.
* Testing: Tasks being reviewed to see if they meet the acceptance criteria and work as expected.
* Blocked: Tasks that are blocked or can not be performed due to some technical impediment or dependency between tasks.
* Done: Finally the tasks that were successfully completed.

Pull System Application 

The developer will take the available tasks on the board when they are ready to work on them, which means that they will not depend on a Scrum Master or team lead to assign the tasks.

**Continuous Feature Delivery**

Instead of waiting until the end of a sprint, what you will do is adopt an approach where you deliver features continuously as you complete them, since you can release each milestone as it is completed.

**Define Minimum Viable Tasks **

To ensure that deliveries are fast and continuous, you will break large tasks into small, manageable units (such as development tasks for a specific component or part of a feature).

* The divide large functionalities into small tasks.

* The finish each task individually.

* Deliver immediately after completing each task.

## Review and Optimization Phase

**Weekly Progress Review**

At the end of each week check in with the Tutor to see and review completed tasks and those in progress. Evaluate if any task is stuck or not flowing as it should. With the objective of receiving feedback from the tutor on the development of the application.

**Backlog Update**

When reviewing the workflow, also check your backlog to make sure it is up to date and that priorities have not changed. If any task is blocked or does not make sense, reorganize the backlog.

**Use of metrics**

**Cycle Time Application**

Define Task States:

* Starts when you start working on a task.

* Ends when the task is completely ready (in production or delivered).

**Measuring Cycle Time**

The github tool will be used to measure the time it takes from when a task enters the “In Progress” status until it moves to “Done”.

**Sprint Metrics Application**

**Velocity**

When defining User Stories:


Tee decide to use Story Points, assign points to each task according to its complexity:

* 1: Very simple or small task, without much complexity.

* 2: Small task, but requires a little more work or has a light complexity.

* 3: Medium complexity task, which involves more steps or integration with other parts of the system.

* 5: Relatively complex task, which involves design, testing and more interaction with other modules or services. 

* 8: Large or complex task, likely to require multiple steps, detailed design and extensive testing. 


**Measure your Velocity**

At the end of each cycle (every 2 weeks), add up the points of all completed user stories and that will be the Velocity.

This will give an idea of how many points or tasks you can realistically handle within a given period.


**Adjust your Planning**

Using the Velocity will allow you to better plan your tasks and work over the next few weeks.


