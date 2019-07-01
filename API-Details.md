| Title                | Description                                                  |
|----------------------|--------------------------------------------------------------|
| Name                 | login                                                        |
| URI                  | `/login`                                                     |
| Method               | POST                                                         |
| Authenticated        | No                                                           |
| Payload Structure    |  ```{    "username": <string>,   "password": <string>  } ``` |
| Success Response     | Header ``` Authorization →Bearer <JWT_TOKEN>  ```            |
| Custom Error Message | N/A                                                          |
| Developer            | Tim                                                          |

| Title                | Description                                                  |
|----------------------|--------------------------------------------------------------|
| Name                 | register                                                        |
| URI                  | `/api/user/register`                                                     |
| Method               | POST                                                         |
| Authenticated        | No                                                           |
| Payload Structure    |  ```{    "username": <string>,   "password": <string>  } ``` |
| Success Response     | Header ``` Authorization →Bearer <JWT_TOKEN>  ```            |
| Custom Error Message | N/A                                                          |
| Developer            | Tim                                                          |

