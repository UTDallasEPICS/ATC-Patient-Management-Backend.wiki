# Summary

Employees need to be able to record patient data, create customized programs (plans) and reports, and manage access to data. 

Employees may be admins, case managers, or technicians, in decreasing order of privilege. 

Students have personal information, attend sessions with employees, and have programs. 

Sessions (reports) involve a student and at least one employee, and include the reporting data for the session as well as the structure of the report at the time of session saving - this is COPIED from the state of the student's program entry. 

Programs contain behaviors - these are COPIES of behavior templates, NOT foreign key references. When a behavior is added to a program, the structure is duplicated over. 

Behavior templates describe the behavior, with name, description, data type, and eventually completion criteria. 

Employees need to be able to manage students and behaviors. Managing students includes CRUD, managing the associated program, creating new reports, and viewing reports. Managing behaviors is CRUD. 

Admins can manage which case managers and technicians have access to/can record data for a given student, and case managers can manage which technicians have access.

Reports display graphs of behaviors over sessions. The UX for this is yet to be fully determined. 
