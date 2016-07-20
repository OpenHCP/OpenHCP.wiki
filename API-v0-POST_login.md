### description

Log into the system.

### method

POST

### parameters

- user (required)
 - client name (all), domain name (domain DNS), email address (one account), @domain (mails in the domain)
 - "/^[a-z0-9./-@]+$/"
- password (required)

### parameters JSON

{"user":string,"password":string}

### output

- HTTP cookie session (secure, httponly)
- HTTP status code
 * 200 - OK
 * 401 - Unauthorized
- JSON
 * status - bool status of signing in
 * info - description of status

### output JSON

{"status":bool,"info":string}
