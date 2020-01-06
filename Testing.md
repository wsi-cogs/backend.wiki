# Testing Instructions

* Start local PostgreSQL database instance
* Ensure that the Pagesmith authentification is disabled in configuration for the COGS backend server. 

File: 
`config.yaml` 

Relevant Lines:
```
pagesmith_auth: 
enabled: False
```

* Initiating the COGS backend server should add several dummy users. Relevant File: `/db/interface.py` 




The COGS application can be thought of a [state machine](State-Machine) where each rotation goes through a series of state transitions from creation to completed.  To simulate a particular state of rotation,  toggle the following flags: 


`Project_Group' Table:

- `student_viewable` – whether students are allowed to view the projects in the rotation
- `student_choosable` – whether students are allowed to submit votes for their preferred projects for the rotation
- `student_uploadable` – whether students are allowed to upload reports for their project in this rotation
- `can_finalise` – whether the Graduate Office can finalise the assignment of projects to students
- `read_only` – whether supervisors/the Graduate Office are allowed to create/delete projects or pre-assign students to projects

`Project` Table:

- `uploaded`
- `grace_passed`

 


There are four possible user roles to test for: student, grad_office, supervisor and cogs_member. 
