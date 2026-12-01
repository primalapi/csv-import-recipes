Result (verdict FAIL, 3 errors, 0 warnings; live run on build 1.0.4):

| row | column | value | code |
|---|---|---|---|
| 3 | LastName | (empty) | `REQUIRED_EMPTY` |
| 4 | Company | (empty) | `REQUIRED_EMPTY` |
| 4 | Email | fay@@example.com | `INVALID_EMAIL` |

Row numbers count the header as row 1.
