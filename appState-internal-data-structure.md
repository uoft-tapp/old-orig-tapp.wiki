### DB data
```
"applicants": {
  "fetching": int,                 # count of currently active GET requests for this resource
  "list": {  
    applicantId: {  
      "lastName": string,  
      "firstName": string,  
      "utorid": string,  
      "email": string,  
      "phone": string,  
      "studentNumber": string,  
      "address": string,  
      "dept": string,  
      "program": string,  
      "year": string,
      "notes": string  
    }
  }  
}  
         
"applications": {  
  "fetching": int,                 # count of currently active GET requests for this resource
  "list": {
    applicantId: [{  
      "taTraining": boolean,  
      "academicAccess": boolean,  
      "round": string,  
      "prefs": [{
        "positionId": int,
        "preferred": bool          # whether this course is ranked above the other courses in the application
      }],
      "rawPrefs": string,  
      "exp": string,  
      "qual": string,  
      "skills": string,  
      "avail": string,  
      "other": string,  
      "specialNeeds": string  
    }]
  }
}

"assignments": {
  "fetching": int,                 # count of currently active GET requests for this resource
  "list": {
    applicantId: [{
      "positionId": int,
      "hours": int,
      "id": int,                   # ID of the assignment itself
      "locked": boolean
    }]
  }
}

courses: {
  "fetching": int,                 # count of currently active GET requests for this resource
  "list": {
    positionId: {
      "round": string,
      "name": string,
      "code": string,
      "campus": string,
      "instructors": [instructorId (int)],
      "estimatedPositions": int,
      "estimatedEnrol": int,
      "positionHours": int,
      "assignmentCount": int,
      "qual": string,
      "resp": string
    }
  }
}

"instructors": {
  "fetching": int,                 # count of currently active GET requests for this resource
  "list": {
    instructorId: name (string)
  }
}
```
### View data
```
nav: {
  role: string,

}
```