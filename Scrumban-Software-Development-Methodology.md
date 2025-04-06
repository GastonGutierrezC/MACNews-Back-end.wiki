#  Planning Phase


## Functional Requirements (What the application does)

**User and role management**

* User registration.
* Assignment of roles (reader, journalist, administrator).
* Application to become a journalist.
* AI-assisted review of journalist applications.
* Automatic AI approval of journalist applications.
* Manual approval of applications by Administrators.

**Journalist channels**

* Creation of journalist channels
* Monitoring of journalist channels by users.

**News from journalists**

* Creation of news by journalists.
* Validation of journalistic content with AI (ethical verification).
* Tracking of publication views.
* News removal by journalists.

**News recommendations and news search**

* Generation of personalized news recommendations with AI.
* Intelligent news search.
* Filtering of news and channels according to categories or approaches.

**Metrics and analysis**

* Visualization of news statistics with the help of AI.
* Trend detection in post comments using AI

**Post comments**

* Comments on journalists' channel.
* Comment moderation (with blacklist for offensive words).

## Non-Functional Requirements (What the application should look like)

**Security**

* Data security
* Role-based access control
* Endpoint protection

**Architecture and Design**

* Modern web application architecture (client-server, possibly microservices).
* Efficient and scalable database design.
* Mockups of the application for early visualization of the interface.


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
* Review of the application of journalists with IA
* Approbation of the application with IA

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
* Comment moderation (black list)

## Just In Time Prioritization (JIT)

Tasks are prioritized only when necessary, avoiding planning waste.

**Prioritization Criteria**

Before deciding which tasks will be taken in each iteration, define the criteria by which you will prioritize the user stories.

* User impact → Is it a critical functionality for the main flow?

* Dependencies → Does it need another story to be finished first?

* Effort required → Is it a small, quick task or a large story that requires more planning?

* Technical feasibility → Are there technical obstacles that make implementation difficult?

* The Project will use the following when prioritizing a task: Urgent, High, Normal, Low.

**Definition of Work in Progress Limit (WIP)**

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

**Pull System Application**

The developer will take the available tasks on the board when they are ready to work on them, which means that they will not depend on a Scrum Master or team lead to assign the tasks.

**Continuous Feature Delivery**

Instead of waiting until the end of a sprint, what you will do is adopt an approach where you deliver features continuously as you complete them, since you can release each milestone as it is completed.

**Define Minimum Viable Tasks**

To ensure that deliveries are fast and continuous, you will break large tasks into small, manageable units (such as development tasks for a specific component or part of a feature).

* The divide large functionalities into small tasks.

* The finish each task individually.

* Deliver immediately after completing each task.

**Velocity**

When defining User Stories:


Tee decide to use Story Points, assign points to each task according to its complexity:

* 1: Very simple or small task, without much complexity.

* 2: Small task, but requires a little more work or has a light complexity.

* 3: Medium complexity task, which involves more steps or integration with other parts of the system.

* 5: Relatively complex task, which involves design, testing and more interaction with other modules or services. 

* 8: Large or complex task, likely to require multiple steps, detailed design and extensive testing. 


**Definition of Ready (DoR) and Definition of Done (DoD)**

**Definition of Ready (DoR)**

Before a task can begin, it must meet the following criteria:
* Clear description: The task must be well defined, including its purpose and expected outcome.
* Acceptance criteria: There must be a list of conditions that validate that the task fulfills its purpose.
* Resolved dependencies: If the task depends on another task, that dependency should be completed or there should be a clear plan to handle it.
* Priority established: The task must be prioritized in the backlog to know if it is urgent or can wait.
* Estimate assigned: The task should have a number of Story Points assigned to it to measure its effort.
* Design/Specifications ready (if applicable): If the task requires UI/UX design or technical documentation, these must be ready.

**Definition of Done (DoD)**

A task is only considered completed when it meets the following:
* Completed code: All functionality is implemented and ready for review.
* Unit tests performed: Basic tests have been run to ensure that the functionality does not break anything.
* Reviewed and documented code: There are no visible bugs, the code is clean and well documented for future modifications.
* Meets acceptance criteria: All task requirements are validated.
* Validated UI/UX (if applicable): If it affects the interface, it must have been reviewed to meet the expected design.

## Review and Optimization Phase

**Document daily progress **

You plan to document everything you work on daily by answering the questions:

> What did I do ? 

> what am I going to do ?

> and Is something blocking me ?

* See how far I have progressed in a week or month.
* It helps me to identify delays or blocks in time.
* It will make it easier for me to look back and evaluate my productivity.
* It helps me build better work habits.
* See if I'm making the right progress (not just working hard, but making good progress).

**Weekly Progress Review**

At the end of each week, perform user stories of completed and in-progress tasks. Evaluate if any task is stuck or not flowing as it should. In order to evaluate the progress and then update the backlog if needed, to prioritize tasks, if any task is blocked or does not make sense, reorganize the backlog.

**Meetings with the Stakeholder**

Meetings with the Stakeholder who is my client at the end of each Sprint in order to evaluate the progress of the product and receive recommendations of the functionalities and views of the product that were achieved and receive the client's recommendations.

**Use of metrics**

**Cycle Time Application**

The Cycle Time measures how long a task takes from the time you start working on it until it is finished.

* It starts counting when a task enters the “In Progress” column.
* It stops when the task enters “Done”.
* It is used to analyze the actual speed of task execution and detect bottlenecks.

**Sprint Metrics Application**

It is the set of metrics that are applied during a sprint (work period in Scrum) to measure team performance.

Metric What it measures

* Velocity:  How many story points were completed in the sprint.
* Burndown Chart:  Shows how much work remains to be done day by day.
* Burnup Chart:  Shows how much work has been completed in total.
* Defect Density:  Number of bugs per unit of functionality.
* Escaped Defects:  Errors found after the sprint.

