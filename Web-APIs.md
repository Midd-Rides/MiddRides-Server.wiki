### /shutdown
* Shut down MiddRides server completely
* Method: POST
* Parameters:
    - `password`: Admin password for MiddRides server, ask [Peter Wang](http://tpeterw.github.io) (taow@middlebury.edu) for more information
* Response:
    - `error` - `String`: error if any
    - `status` - `boolean`: server running status, `false` if shutdown success

### /turnon
* Turn MiddRides server on
* Method: POST
* Parameters:
    - `password`: Admin password for MiddRides server
* Response:
    - `error` - `String`: error if any
    - `status` - `boolean`: server running status, `true` if turn-on success

### /dispatcher
* Enter dispatcher login page
* Method: GET
* Parameters: N/A
* Response: [HTML]

### /pubsafe
* Enter dispatcher home page, with all the stops and live information
* Method: GET
* Parameters:
    - `password`: Admin password for MiddRides server
* Response: [HTML]