### API v0 (WIP)

Users can login as:
- "clientname" - can change anything that's connected to that client - domains, users, quota, billing, etc.
- "domainname" - can change name servers and domain records, see expiration
- "@domainname" - admin of mail users for that domainname, spam policies
- "$resellername" - reseller account - can see basic info about his clients - can't change their settings
- "#administratorname" - administrator account - one that rules them all and in the server bind them

- [[POST /login|API-v0-POST_login]] - log into the system (sign in)

- [[GET /clients|API-v0-GET_clients]] - get clients list
- POST /client/add - add new client
- [[GET /client|API-v0-GET_client]] - get client info
- PUT /client/activate - make client active
- PUT /client/deactivate - make client not active
- POST /client/password - set client password
- PUT /client/password - change client password
- DELETE /client - delete client

- GET /mail/domains - get mail domains list
- POST /mail/domain/add - add mail domain to user
- GET /mail/domain - get mail domain info
- PUT /mail/domain/activate - activate mail domain
- PUT /mail/domain/deactivate - deactivate mail domain
- POST /mail/domain/password - set mail domain password
- PUT /mail/domain/password - change mail domain password
- DELETE /mail/domain - delete mail domain

- GET /mail/users - get users list from mail domain
- POST /mail/user/add - add user to mail domain
- GET /mail/user - get user info from mail domain
- PUT /mail/user/activate - activate user from mail domain
- PUT /mail/user/deactivate - deactivate user from mail domain
- POST /mail/user/password - set user domain from mail domain
- PUT /mail/user/password - change user domain from mail domain
- DELETE /mail/user - delete user from mail domain
