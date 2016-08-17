### /shutdown
* Method: POST
* Parameters:
    - `password`: Admin password for MiddRides server, ask [Peter Wang](http://tpeterw.github.io) (taow@middlebury.edu) for more information
* Response:
    - `error` - `String`
    - `status` - `boolean`: server running status, `false` if shutdown success

### /turnon
* Method: POST
* Parameters:
    - `password`: Admin password for MiddRides server
* Response:
    - `error` - `String`
    - `status` - `boolean`: server running status, `true` if turn-on success