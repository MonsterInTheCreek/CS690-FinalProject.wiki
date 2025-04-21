![Tasks Domain Model](https://github.com/user-attachments/assets/c9fa7a44-7d1d-468b-a140-ef4ac3c646f9)

## Later Notes
* Notes added after completing all Use Cases and Functional/Non-Functional Requirements:
    * AppTask: compDate field --> Logic does not require this field
    * AppTask: schedDate field name changed to scheduleDate, to be more explicit
    * AppTask: added isSupply field to denote those tasks that are traditional tasks vs supply reorder tasks
    * ActionSupply: Composition from TaskAction changed to Aggregation from AppTask to decouple
    * ActionSupply: amtCanChange field name changed to amountCanChange, to be more explicit
    * ActionSupply: amt field name changed to amount, to be more explicit

Will update Domain Model diagram prior to V3 release to match state of project.