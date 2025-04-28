## Introduction
Thank you for your interest in sharing development of this Task App!

App written by David Turner as part of Ball State University CS 690, Spring 2025.

Development primarily occurred locally on my Mac using Jetbrains Rider.

## Project Overview
The project is written in C# using the .NET 8.0 framework.  It should run well on any system with the .NET runtime.

The app is fairly simple and straightforward task tracking application, intended for use in cleaning domain.  You are welcome to use it for any task that follows the use case of Action (verb) Target (noun), such as "clean bathroom".

## Local Development
To get started with local development, please fork this repo to your computer.

You will of course need the .NET 8.0 framework installed.  Please install from [here](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

The app uses the Spectre Console.  Please install from [here](https://spectreconsole.net/quick-start).

## Protected Main Branch
For the safety of this project and all users, the main GitHub (origin) branch is protected in two ways:
1. All pushed code must be on a feature branch.  Please push your branch upstream on your fork using:
`git push --set-upstream origin [your-branch-name]`
Then on your fork, create a Pull Request.  Please detail the changes you made.  We will review, and if it is of good quality, we will merge onto main.
2. Additionally, all pushed changes have automatic unit testing applied prior to merge.  You can see these tests and run them locally from your fork in the Tasks.Tests directory.

## Good first issue
Looking for something easy to help with?  Late in development I realized that class AppTask, the field Frequency should be nullable.  In the case of supply reorder tasks, these will never be repeated on a schedule, so the value of the Frequency field should allow null value.  In current state, I use value of -1 catch to detect this, but it's kind of kludgy.  Why don't refactor this to actually allow for this field to accept value of null, and rewrite the associated catch in ListTasks() method of TaskManager?  Thank you for the help!