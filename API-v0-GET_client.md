### description

Get client info.

### method

GET

### parameters

1. none - gets data about signed-in client
2. name - gets data about specified client username
3. id - gets data about specified client id

### parameters JSON

1. none
2. {"name": string}
3. {"id": integer}

### output

- HTTP cookie session (secure, httponly)
- HTTP status code
 * 200 - OK
 * 401 - Unauthorized
- JSON
 * status - bool status of signing in
 * info - description of status
 * list of the clients basic data
  - id - client id
  - name - name of the client
  - gid - unix group id
  - active - does this client have active services

### output JSON

{"status": bool, "info": string, "data": {"id": integer, "name": string, "gid": integer, "active": integer})
