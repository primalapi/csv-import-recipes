Result (verdict FAIL, 5 errors, 0 warnings; live run on build 1.0.3, documented in the CSV Import Validator README):

| row | column | value | code |
|---|---|---|---|
| 3 | Status | published | `NOT_ALLOWED_VALUE` |
| 3 | Price | 9.9x | `INVALID_DECIMAL` |
| 3 | Inventory quantity | ten | `INVALID_INTEGER` |
| 3 | Image position | 0 | `BELOW_MIN` |
| 4 | Price | -3 | `BELOW_MIN` |

Row numbers count the header as row 1.
