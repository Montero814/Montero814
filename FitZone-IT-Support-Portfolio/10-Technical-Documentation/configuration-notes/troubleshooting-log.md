# Troubleshooting Log

| Issue | Action | Result | Evidence |
| --- | --- | --- | --- |
| Client could not use the domain's DNS with its default server | Set the client DNS to the domain controller and flushed the cache | fitzone.local resolved | A9 |
| Domain join rejected the credentials | Retried with the correct domain credentials | Client joined the domain | A8 |
| Share sign-in blocked by "password must be changed" | Updated the test account's password-change setting | it.test connected to the share | (described in project document) |
| osTicket installer reported MySQLi missing | Enabled required PHP extensions and rechecked | Required prerequisites passed | O7 |
| PHP warned that MySQLi was loaded twice | Found duplicate php.ini entries and corrected the file | MySQLi loaded without warnings | O6 |
