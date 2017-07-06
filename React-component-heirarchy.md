```
                                                  App
                                                   |
                                                 Router
     ┌----------┬-------------------┬--------------┴-------┬---------------------------------------┬-----------┐
NavbarInst   Courses               ABC            Unassigned / Assigned                         Summary    Applicant
      ┌---------┴┐           ┌------┴-------┐      ┌-------┴--------------------┐                  |           |
  CourseList  CourseForm...  |              |  Un/AssignedTableMenu  Un/AssignedApplicantTable  <TBD>   AssignmentForm
                             |              |                                           
                         CourseMenu    CoursePane(0..4)
                               ┌------------┴-----------┐
                         ABCApplicantTable(1..2)   ABCTableMenu
```