## Use Instructions
* Recall from the [Deployment Instructions](https://github.com/MonsterInTheCreek/CS690-FinalProject/wiki/Deployment-Instructions) to launch via CLI command "dotnet Tasks.dll"
* At first launch, a version page displays current version and current known limitations:

![Screenshot 2025-04-12 at 11 03 42 AM](https://github.com/user-attachments/assets/cd63fe01-fbdf-44a3-b527-97bcb5165cd2)
* The targets and actions UI, while you can add elements successfully, you cannot yet remove items, and these are not used in new task generation.
* Likewise, the lower priority supplies workflow hasn't been implemented yet.

## App entry point
* To interface, simply type the commands as displayed and press enter.  The deeper interface commands will always quit back to this entry point.
* Notice that due tasks are listed here.

![Screenshot 2025-04-12 at 11 03 59 AM](https://github.com/user-attachments/assets/ce020179-57d2-4abe-a6ab-bbdbd8f4242c)

## Adding a task
* From entry point, type "tasks" and press enter.  This will allow you to view current tasks and add new tasks.
* The task "action" is the verb, ie clean.
* The task "target" is the noun, ie bathroom.
* Schedule date of first completion of the task, ie 04/12/25
* Frequency is how often the task will need to reoccur, in days

## Completing a task
* Type "complete" and press enter to change to task completion screen
* Tasks due date is not absolute.  User may complete tasks early if they wish.
* Select a task to complete by number.  This will then reschedule the new due date of this task by today's date + frequency value.

