**Tasks Management** application is made for managing small projects (project management system).  

Projects are used to organize tasks into logical units. 
Tasks are used as a child of project. One task can belong to one project and one project can have many tasks. Each task has it’s status(new, in progress, finished). 
Users and their required roles - Administrator, Project Manager and Developer. 

Administrator can view, create, modify and delete Projects, Tasks, Users, Roles and Statuses. 

Project Managers can create Projects and Tasks. 

User can modify task. 

JWT is used for authorization and for UI is used Swagger. 

The best way to see which HTTP methods are used is to use Swagger and clicking on a specific controller. DELETE methods do soft delete (not hard delete) - DeletedAt and IsDeleted are being modified. For each POST method there is validation which is specified for each controller, same for PUT methods where they exist.



