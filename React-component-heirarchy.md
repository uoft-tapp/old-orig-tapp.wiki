```
                                                  App
                                                   |
                                                 Router
     ┌----------┬-------------------┬--------------┴-------┬-------------------------┬-----------┐
NavbarInst   Courses               ABC            Unassigned / Assigned           Summary    Applicant
         ┌------┴-----┐      ┌------┴-------┐      ┌-------┴--------------------┐    |           |
     CourseList  CourseForm  |              |  ApplicantTableMenu  ApplicantTable  <TBD>   AssignmentForm
                             |              |                                           
                         CourseMenu    CoursePanel(0..4)
                               ┌------------┴-----------┐
                         ApplicantTable(1..2)   ApplicantTableMenu
```