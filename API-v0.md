### API v0 (WIP)

- POST /login - log into the system (sign in)

- GET /clients - get clients list
- POST /client/add - add new client
- GET /client - get client info
- PUT /client/activate - make client active
- PUT /client/deactivate - make client not active
- DELETE /client - delete client

- GET /mail/domains - get mail domains list
- POST /mail/domain/add - add mail domain to user
- GET /mail/domain - get mail domain info
- PUT /mail/domain/activate - activate mail domain
- PUT /mail/domain/deactivate - deactivate mail domain
- DELETE /mail/domain - delete mail domain

- GET /mail/users - get users list from mail domain
- POST /mail/user/add - add user to mail domain
- GET /mail/user - get user info from mail domain
- PUT /mail/user/activate - activate user from mail domain
- PUT /mail/user/deactivate - deactivate user from mail domain
- DELETE /mail/user - delete user from mail domain
