## Scenario - A Day in the Life of Sam

**Morning:**  Sam pours a cup of coffee and surveys the living room. There’s dust on the shelves, crumbs on the couch, and a pile of laundry in the corner. “Didn’t I just clean this last week?” Sam wonders.
Flipping through mental notes, Sam realizes there’s no system to track what’s been cleaned and when. “I’ll vacuum later,” they mutter, already running late for work.

**Late Morning:** At work, Sam overhears a coworker talking about their cleaning routine. “I do laundry on Tuesdays, vacuum on Fridays, and deep clean once a month,” the coworker says proudly.
Sam sighs, thinking about how they clean only when things look messy. “I should be more consistent,” Sam thinks, but they have no idea where to start.

**Lunch:**  Over lunch, Sam remembers the stack of cleaning supplies gathering dust under the sink. They think about checking expiration dates on some of the products—like the old floor cleaner—but the idea quickly gets lost as another email comes in.

**Afternoon:**  Sam stops by the grocery store after work to grab some essentials. In the cleaning aisle, they pause to wonder if they need more sponges or paper towels. “I think I still have some at home,” they say, but grab extras just in case.

**Evening:**  Back home, Sam looks around at the messy kitchen and piles of clutter. There’s no rhyme or reason to what gets cleaned when, and it feels overwhelming. “If only there were an easy way to organize this,” Sam mutters, opening a box of new sponges.

## Business Requirement
Provide a framework for user to track cleaning state over time, with due dates, as well as state of cleaning supplies and their purchase.

## Use Cases
* [UC-01](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22UC01%3A%20Update%22): Update cleaning tasks (state)
* [UC-02](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22UC02%3A%20Review%22): Review cleaning tasks (state)
* [UC-03](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22UC03%3A%20Inventory%22): Track inventory status (state)

## Functional Requirements
Relative priority key: 🔴 -> high priority, 🟡 -> medium priority, 🟢 -> low priority
* UC-01: Update cleaning tasks
    * [FR-01](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/1): Add a task (with frequency & start date) 🔴
    * [FR-02](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/2): Remove a task 🟡
    * [FR-03](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/3): Update an existing task (change frequency & next occurrence, ie postpone) 🟡
    * [FR-04](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/4): Complete a task 🔴
    * [FR-14](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/21): CRUD Targets 🟡
    * [FR-15](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/22): CRUD Actions 🟡
    * [ROB-02](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/14): System not dependent on user completing task on stated date.  (Early and late completion should be valid). 🟡
* UC-02: Review cleaning tasks
    * [FR-05](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/5): Display tasks for today 🔴
    * [FR-06](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/6): Display future tasks by date 🟡
    * [FR-07](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/7): ~~Display historic tasks by date 🟢~~ [Superseded by FR-13]
    * [FR-13](): Display current days since last cleaning of each task 🟡
    * [USE-02](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/16): Global to-do visibility maintained, not dependent of which sub-system currently visible. 🟢
* UC-03: Track inventory status
    * [FR-08](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/8): Add an inventory supply (with amount status) 🟢
    * [FR-09](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/9): Remove an inventory supply 🟢
    * [FR-10](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/10): Update inventory supply amount status (both independent and invoked from FR-04) 🟢
    * [FR-11](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/11): Display current inventory supply amounts 🟢
    * [FR-12](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/12): Low/out status invoke FR-01, repurchase as cleaning task 🟢

## Non-Functional Requirements - [Global](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22Global%20NFR%22)
These NFR not tied to specific Use Case:
* [ROB-01](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/13): System shall be designed such that user cannot return error state. 🔴
* [USE-01](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/15): System shall provide consistent and attractive user interface. 🟡
* [QA-01](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/17): Use CI/CD automated unit testing prior to PR / branch merge 🟡
* [POR-01](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/18): Releases to function cross-platform (excluding mobile: iOS/Android) 🔴
* [USE-03](https://github.com/MonsterInTheCreek/CS690-FinalProject/issues/20): User shall be able to Quit gracefully from all menus 🟡

## Constraints
Project must be completed in .NET 8 using CLI as interface.

## Future Enhancements (Out-of-Scope)
Most or all of these may be out of scope for this project.
* FE-01: Improve date interface to use Spectre.Console calendar
* FE-02: Make pretty congrats screen when user completes a task
    * FE-03: Track "score" of days completed prior or on due date, with escalating congrats screen (encourage consistent behavior)
* FE-04: Port state data from text files to database
* FE-05: Cloud based, interact with RESTful API service
    * FE-06: Notifications via SMS or email
    * FE-07: Allow for multiple users, each using own Auth and individual user state
* FE-08: Track supply inventory by "freshness date" or similar
* FE-09: Package for use on mobile devices; may or may not require full GUI instead of CLI
* FE-10: Upgrade FR-13 to add visual representation with scaled shading of days since last cleaning