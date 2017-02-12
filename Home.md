# INTRODUCTION TO SERVICE DESIGN AND ENGINEERING
# FINAL PROJECT
##  Business Logic

The Business Logic service receives requests from the client layer, gets requests from the UI, asks proper data from Storage Service, processes it and sends it to the UI. Computation and comparison of the pre-registered goal value (in the DB) and current measure value takes places here. Developed using REST.

## Service Endpoints
### 1. GET /introsde/businessLogic/getPersonDetails

This request uses JSON and returns the details of the user along with his health profile information.

[Try](https://businesslogic.herokuapp.com/introsde/businessLogic/getPersonDetails)

e.g:

```
{  
   "idPerson":1,
   "name":"Uzoma",
   "lastname":"Chukwudi",
   "birthdate":"1986/05/21",
   "lifeStatus":[  
      {  
         "measure":"weight",
         "value":"65"
      },
      {  
         "measure":"height",
         "value":"1.74"
      },
      {  
         "measure":"steps",
         "value":"6000"
      },
      {  
         "measure":"water",
         "value":"3"
      },
      {  
         "measure":"sleep",
         "value":"7"
      }
   ]
}
```

### 2. GET /introsde/storage/getGoals

This request returns the list of the goals and their value in JSON.

[Try](https://businesslogic.herokuapp.com/introsde/businessLogic/getGoals) 

e.g:

```
[  
   {  
      "type":"steps",
      "value":3000,
      "idGoal":1
   },
   {  
      "type":"water",
      "value":3,
      "idGoal":2
   },
   {  
      "type":"sleep",
      "value":8,
      "idGoal":3
   }
]
```

### 3. GET /introsde/storage/updateHP/1

This request compares the goal value which is set with the user current health profile value and uses JSON.

[Try](https://businesslogic.herokuapp.com/introsde/businessLogic/compare/steps)

Body response e.g: 

```
 {
  "comparisonInfo": {
    "result": "Ok",
    "goalValue": 3000,
    "measure": "steps",
    "lifeStatusValue": 5000
  }
}
```
