Welcome to the Eudaemon wiki!

These are the routes that are currently implemented

### `/login` - `GET` 
Use this data to populate the login form
```
body = { email: String, password: String }
```
```
example response = {
    "cwc": [
        "S2RXMzLQrkf9UWWQmTFq",
        "chennai-cwc1"
    ],
    "cci": [
        "chennai-cci1"
    ],
    "dcpu": [
        "WaMhgeFtHnKMxr98nXwI",
        "chennai-dcpu1"
    ]
}
 ```

### `/login` - `POST`
Login route
```
body = { email: String, password: String, role: String, organisation: String };
```

### `/child` - `POST`
* Add a new child to the system
* Route CANNOT be accessed by CCI
``` 
body: {child's data - can be anything }
```

### `/child/:id` - `PUT`
* Update the child's data
* :id in the params is the id of the child
* Route CANNOT be accessed by CCI
```
body: {child's data - can be anything }
```

### `/child/:id/upload/:type` - `POST`
* Upload the child's files
* :type in the params is the type of the file being uploaded
    * Allowed values of type are = "sir" | "photo" | "medrep" | "parentletter" | "icp"
* :id in the params is the id of the child
* Route CANNOT be accessed by CCI

### `/child/:id` - `GET`
* Get a particular child's data
* A CCI can only access the child's data if he/she is placed at that CCI

### `/cci` - `POST`
* Create a new CCI
* Can only be accessed by DCPU
* A DCPU can only create a CCI in their district
```
body = {
    district: String,
    cciName: String,
    cwc: String,
    classification: "GOVT" | "NGO",
    inChargeName: String,
    inCharge: String,
    state: String,
}
These are just the required fields, Other data can be sent but are not validated in the backend
```

### `/cci/:id` - `PUT`
* Update or Edit a CCI's data
* :id in the params is the id of the CCI
* Can only be accessed by DCPU
* A DCPU can only create/edit a CCI in their district
```
body = { district: String }
These are just the required fields, Other data can be sent but are not validated in the backend
```

### `/cci/:id` - `GET`
* Get a CCI's data
* :id in the params is the id of the CCI
* A CCI can only view their own data and not other CCI's

### `/employees` - `POST`
* Create an employee/inCharge
* Can only be accessed by DCPU
* A DCPU can only create/edit an employee in their district
```
body = { name: String, district: String }
```

### `/employees/:id` - `PUT`
* Update or Edit an employee's data
* :id in the params is the id of the employee
* Can only be accessed by DCPU
* A DCPU can only create/edit an employee in their district
* To make an employee the inCharge of a CCI, add the "workingAt" property with the CCIName
```
body = { district: String } 
```

### `/employees/:id` - `GET`
* Get the employee's data
* :id in the params is the id of the employee
* A CCI can only access the employee's data if the employee is working there
    * This is done by checking the employee's "workingAt" property

### `/guardian` - `POST`
* Create a guardian profile
* Cannot be accessed by CCI
```
body = { childId: String, name: String }
```

### `/guardian/:id` - `PUT`
* update or edit a guardian's data
* :id is the id of the guardian 
* cannot be accessed by CCI

There is no GET route for a single Guardian profile. You can get the Guardian's data by accessing the data of the child of the guardian.
It will automaically be populated by the appropriate guardian details - `/child/:id` route

### TO be Implemented

* Delete routes for CCI, employee, child and guardian
* Admin routes for creating, editing and deleting CWCs, POs and DCPUs
* special routes for SAA if any
* notification and messaging system - later


