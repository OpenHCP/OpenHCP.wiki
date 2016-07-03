### description

Get clients that can be managed by logged in user.

### method

GET

### parameters

none

### parameters JSON

none

### output

- list of the clients basic data
 - id - client id
 - name - name of the client
 - gid - unix group id
 - active - does this client have active services

### output JSON

{"id": integer, "name": string, "gid": integer, "active": integer}
