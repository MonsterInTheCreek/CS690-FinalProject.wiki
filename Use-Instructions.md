## Use Instructions
* Recall from the [Deployment Instructions](https://github.com/MonsterInTheCreek/CS690-FinalProject/wiki/Deployment-Instructions) to launch via CLI command "dotnet Tasks.dll"
## Splash screen
* At first launch, a version page displays current version and release notes:

![Screenshot 2025-04-28 at 7 26 43 PM](https://github.com/user-attachments/assets/6d448298-da40-4be5-91a7-7275d2599b49)

## Main Entry Point
* The main entry point is below, most sub-menus will return to this point.  Note today's date at the top and, the tasks that are due today below.  This is the main screen you will interface from.  

* Tasks are built from Actions and Targets, for example: "clean bathroom" is derived from a choice from the current Actions values and a choice from the Target values.

## Review Tasks

![Screenshot 2025-04-28 at 7 26 57 PM](https://github.com/user-attachments/assets/1c12451b-5cfd-402d-9859-89f418a2c245)

* Inside the Review tasks sub-menu you can Add a task, List current tasks, Remove a task, and Complete a task.

![Screenshot 2025-04-28 at 7 31 45 PM](https://github.com/user-attachments/assets/64ee37cf-10a6-4a2d-a0f3-fbb83628a0ca)

## Reviewing Tasks

* Always best to see what tasks are currently pending.
    * Actions are verbs like "sweep"
    * Targets are nouns like "kitchen"
    * Scheduled date is the next scheduled occurrence of the task
    * Tasks are scheduled to occur at regular intervals.  Frequency is the number of days since last occurrence to reschedule after completion.
    * Days since previous occurrence tracks history.  Note that for new tasks it will be N/A.

![Screenshot 2025-04-28 at 7 31 57 PM](https://github.com/user-attachments/assets/6a9c17da-6b03-4d2a-9bca-985ae368cd35)

## Adding a new Task

* Adding a new task will ask for values from each of the above: Action, Target, Scheduled Date, and Frequency.
* The available Actions and Targets to choose from based on values from those sub-menus.

![Screenshot 2025-04-28 at 7 33 36 PM](https://github.com/user-attachments/assets/692902e0-0a50-4245-99d5-a3567b4ba95b)

## Removing a Task

* So we just added a new task, "clean bathroom", but **oh-noes**, it already exists!  That's silly, we don't want it on here twice!

![Screenshot 2025-04-28 at 7 34 14 PM](https://github.com/user-attachments/assets/caae375a-32ac-46a9-ba67-36bd06188e04)

* To remove a task, choose "Review tasks", then "Remove task".  You will be presented with a list of tasks to remove.

![Screenshot 2025-04-28 at 7 34 33 PM](https://github.com/user-attachments/assets/d0d7d9aa-3721-4b9c-87a5-d9dfaa000638)

## Completing a task

* Better than Removing a Task is Completing a task!  You will interface through a screen similar to removing a task, see above.

* The task you complete will be rescheduled based on the days of Frequency added to today's date.

* And you will have an opportunity to update the value of any supplies that you used.  For example, here we update car wax from 100% to 15%.

![Screenshot 2025-04-28 at 7 36 00 PM](https://github.com/user-attachments/assets/d88ecda8-fc61-4f38-b2fc-8cc2dc7018e2)

## Reorder of supplies

* When a supply drops below 20% remaining value, the reorder of it is automatically added as a task to complete.  See that "reorder car wax" is a new task.  Reorders are always due the day they are invoked so to be visible, but there's no harm in not getting a task done on its schedule date.

![Screenshot 2025-04-28 at 7 36 12 PM](https://github.com/user-attachments/assets/f60f199e-88a8-487d-9f0c-34eaf385ccd6)

## Reviewing Supplies, Targets and Actions

* Supplies can be reviewed, see below.  You can update the remaining amount, but note that some supplies like a broom or rags aren't consumable, so they will stay at 100% forever.

![Screenshot 2025-04-28 at 8 29 05 PM](https://github.com/user-attachments/assets/c64edf15-d8c8-4ebc-b9b2-2d3aa98d6e41)

* And you can update the values of the Targets and Actions, which are used when adding new tasks, see above.

![Screenshot 2025-04-28 at 7 36 58 PM](https://github.com/user-attachments/assets/7665c728-0adf-4297-9b7c-1a2ddaae58ad)

![Screenshot 2025-04-28 at 7 37 14 PM](https://github.com/user-attachments/assets/cda061a7-2965-4633-b170-2a250a974dd9)
