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

- cookie session (secure, httponly)

### output JSON

true
