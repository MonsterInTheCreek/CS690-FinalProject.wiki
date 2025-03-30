## High-level architecture
* Using .NET Model-View-Controller type
* User <> User Interface (view) <> Logic (controller) <> Persistent storage (model)
* Will be of monolithic (not microservices) model.  Microservices model with RESTful API is attractive, but outside current scope.
* Primary system classes to be decoupled and encapsulated:
    * Reader class - ingest state from persistent storage
    * Writer class - write state to persistent storage, both Old and Current files
    * Date handler (static) class - facilitate date ops such as comparisons
    * CRUD class - facilitate Create/Read/Update/Delete of Target, Action, Task, and Supply classes
        * I don't yet know how to implement this.  Will figure out during code writing.
    * UI class - facilitate writing reused user interface so to provide consistent UI
* Persistent storage to be two text based log files: Old and Current tasks
    * Using a database to store is attractive, but outside current scope, not necessary at this scale

**Full transparency**: Unlike domain model, UI models, and activity diagrams which feel largely finished and accurate, the above may evolve still as project enters code writing phases.  I will continue to update Architecture as this project evolves.