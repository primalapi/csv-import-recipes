Result (verdict FAIL, 3 errors, 0 warnings; live run on build 1.0.4):

| row | column | value | code |
|---|---|---|---|
| 3 | Email | (empty) | `REQUIRED_EMPTY` |
| 4 | Email | chris@example | `INVALID_EMAIL` |
| 5 | Email | ana@example.com | `DUPLICATE_VALUE` |

Row numbers count the header as row 1.
