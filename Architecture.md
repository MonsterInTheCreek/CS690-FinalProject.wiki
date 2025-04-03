## High-level architecture
* Using .NET Model-View-Controller type
* User <> User Interface (view) <> Logic (controller) <> Persistent storage (model)
* Primary system classes to be decoupled and encapsulated:
    * Reader class - ingest state from persistent storage
    * Writer class - write state to persistent storage
    * Date handler (static) class - facilitate date ops such as comparisons
    * CRUD class - facilitate Create/Read/Update/Delete of Target, Action, Task, and Supply classes
        * I don't yet know how to implement this.  Will figure out during code writing.
    * UI class - facilitate writing reused user interface so to provide consistent UI
* Persistent storage to be three text based log files: Old and Current Tasks, and Supplies

![Architecture mockup](https://github.com/user-attachments/assets/f33c32eb-c162-4c34-a52f-b1bf0805ad6f)

**Full transparency**: Unlike domain model, UI models, and activity diagrams which feel largely finished and accurate, the above may evolve still as project enters code writing phases.  I will continue to update Architecture as this project evolves.

**Limitations**:
* Monolithic (not microservices) model.  Microservices model with RESTful API is attractive, but outside current scope.
* Using a database to store is attractive, but outside current scope, not necessary at this scale.
* At scale would need to add some form of Auth and user data storage, but that's outside scope.  App is designed for single user.
* Old Tasks log file currently does not have a use, however seems like good data to store for future expansion.