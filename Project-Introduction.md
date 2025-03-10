## Scenario - A Day in the Life of Sam

**Morning:**  Sam pours a cup of coffee and surveys the living room. There’s dust on the shelves, crumbs on the couch, and a pile of laundry in the corner. “Didn’t I just clean this last week?” Sam wonders.
Flipping through mental notes, Sam realizes there’s no system to track what’s been cleaned and when. “I’ll vacuum later,” they mutter, already running late for work.

**Late Morning:** At work, Sam overhears a coworker talking about their cleaning routine. “I do laundry on Tuesdays, vacuum on Fridays, and deep clean once a month,” the coworker says proudly.
Sam sighs, thinking about how they clean only when things look messy. “I should be more consistent,” Sam thinks, but they have no idea where to start.

**Lunch:**  Over lunch, Sam remembers the stack of cleaning supplies gathering dust under the sink. They think about checking expiration dates on some of the products—like the old floor cleaner—but the idea quickly gets lost as another email comes in.

**Afternoon:**  Sam stops by the grocery store after work to grab some essentials. In the cleaning aisle, they pause to wonder if they need more sponges or paper towels. “I think I still have some at home,” they say, but grab extras just in case.

**Evening:**  Back home, Sam looks around at the messy kitchen and piles of clutter. There’s no rhyme or reason to what gets cleaned when, and it feels overwhelming. “If only there were an easy way to organize this,” Sam mutters, opening a box of new sponges.

## Business Requirement
Track cleaning state over time, with scheduled reminders to cleaning tasks including purchase of supplies.

## Use Cases
* UC-01: Update cleaning state 🔴 [higher priorities]
* UC-02: Review cleaning state 🟡 [mid priorities]
* UC-03: Inventory supply tasks 🟢 [lower priorities]

## Functional Requirements
* UC-01: Update cleaning state
    * FR-01: Add a task (with frequency & start date) 🔴 [high priority]
    * FR-02: Remove a task 🔴 [high priority]
    * FR-03: Update an existing task (change frequency & next occurrence, ie postpone) 🟡 [medium priority]
    * FR-04: Complete a task 🔴 [high priority]
* UC-02: Review cleaning state
    * FR-05: Display tasks for today 🔴 [high priority]
    * FR-06: Display future tasks by date 🟡 [medium priority]
    * FR-07: Display historic tasks by date 🟢 [low priority]
* UC-03: Inventory supply tasks
    * FR-08: Add an inventory supply (with amount status) 🟢 [low priority]
    * FR-09: Remove an inventory supply 🟢 [low priority]
    * FR-10: Update inventory supply amount status (both independent and invoked from FR-04) 🟢 [low priority]
    * FR-11: Display current inventory supply amounts 🟢 [low priority]
    * FR-12: Display inventory supplies at low/out status 🟢 [low priority]

## Non-Functional Requirements
* ROB-01: System shall be designed such that user cannot return error state. 🔴 [high priority]
* ROB-02: System not dependent on user completing task on stated date.  (Early and late completion should be valid). 🟡 [medium priority]
* USE-01: System shall provide consistent and attractive user interface. 🟡 [medium priority]
* USE-02: Global to-do visibility maintained, not dependent of which sub-system currently visible. 🟢 [low priority]
* QA-01: Use CI/CD automated unit testing prior to PR / branch merge 🟡 [medium priority]
* POR-01: Releases to function cross-platform (excluding mobile: iOS/Android) 🔴 [high priority]

## Constraints
Project must be completed in .NET 8 using CLI as interface.

## UI Prototypes
[placeholder]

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