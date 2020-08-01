Welcome to the Eudaemon wiki!

These are the routes that are currently implemented

### Note
* Auth token must be in the header almost all the requests sent to the backend
* format : Authorization = Bearer `token`
* the only public route is /login get route

### `/login` - `GET` 
* Use this data to populate the login form
* token not required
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

### `/cci/children` - `GET`
* pass cci name as query params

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

* There is no GET route for a single Guardian profile. You can get the Guardian's data by accessing the data of the child of the guardian.
* It will automatically be populated by the appropriate guardian details - `/child/:id` route

### `/dcpu/:id` - `GET`
Get the dcpu's data. contains notifications if its the authorized user

### `/dcpu` - `GET`
* add queryparams `district`
* Get DCPU data in the district

### `/dcpu` - `POST`
* Create a dcpu
* ADMIN route
```
body = {district: String, name: String, inCharge: String, inChargeName: String}
```

### `/dcpu/:id` - `PUT`
* Edit a DCPU
* ADMIN route

### `/dcpu/:id` - `DELETE`
* delete a DCPU
* ADMIN route

### `/cwc` - `GET`
* queryparams district
* get cwc data in the particular district

### `/cwc/:id` - `GET`
* get CWC data with the particular id
* returns along with notifications if its the authorized user

### `/cwc` - `POST`
* Create a CWC
* ADMIN route
```
body = {district: String, name: String, inCharge: String, inChargeName: String}
```

### `/cwc/:id` - `PUT`
* Edit a CWC
* ADMIN route

### `/cwc/:id` - `DELETE`
* Delete a CWC
* ADMIN route

### `/po` - `GET`
* queryparams district
* Get the PO data from the particular district

### `/po/:id` - `GET`
* get PO data with the particular id
* returns along with notifications if its the authorized user

### `/po` - `POST`
* create a PO
* ADMIN route
```
body = {district: String, name: String}
```

### `/po/:id` - `PUT`
* Edit a PO
* ADMIN route

### `/po/:id` - `DELETE`
* Delete a PO
* ADMIN route

### `/notifications` - `POST`
mark notifications as read
```
body = {notifications: [array of notification ids]}
```
Get the ID of the notification from the id property in the notifications returned in the GET request for respective user

### `/attendance/children` - `GET`
* params: cci
* returns list of children in the cci

### `/attendance/children` - `POST`
upload attendance details of the children
```
body = req.body = {
	attendance: [
		{ id: String, attendance: 'y' | 'n', name: String, timestamp: String },
	],
	cci: String,
}
```

### `/message` - `POST`
send a message
```
req.body = {receiver: String, message: String}
```

### `/message` - `GET`
* Get all the messages between user1 and user2
* send user1 and user2 as params
* response will be an array of objects where each object is a message. The array will be sorted in descending order


### Notifications are currently created for
* CCI created - DCPU, CWC and PO in the district are notified
* Child added to cci or data is updated - The CCI where the child is placed in is notified
* DCPU created - other DCPUs, POs and CWCs in the district are notified
* PO created - other DCPUs, POs and CWCs in the district are notified
* CWC created - other DCPUs, POs and CWCs in the district are notified


### TO be Implemented

* Delete routes for CCI, employee, child and guardian
* ~Admin routes for creating, editing and deleting CWCs, POs and DCPUs~
* special routes for SAA if any - donno if required - will do later if so
* messaging system - later


