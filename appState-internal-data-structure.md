### DB data
```
"applicants": {
  "fetching": int,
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
  "fetching": int,
  "list": {
    applicantId: [{  
      "taTraining": boolean,  
      "academicAccess": boolean,  
      "round": string,  
      "prefs": [{"positionId": int, "preferred": bool}],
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

assignments: {
  applicantId: [{
    positionId: int,
    hours: int,
    id: int,
    locked: boolean
  }]
}

courses: {
  positionId: {
    round: string,
    name: string,
    code: string,
    campus: string,
    instructors: [instructorId (int)],
    estimatedPositions: int,
    estimatedEnrol: int,
    positionHours: int,
    assignmentCount: int,
    qual: string,
    resp: string
  }
}

instructors: {
  instructorId: name (string)
}
```
### View data
```
nav: {
  role: string,

}
```