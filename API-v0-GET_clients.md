### description

Get clients that can be managed by logged in #administrator.

### method

GET

### parameters

none

### parameters JSON

none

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
