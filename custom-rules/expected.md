Result (verdict FAIL, 5 errors, 0 warnings; live run on build 1.0.4):

| row | column | value | code |
|---|---|---|---|
| 3 | order_id + line | A-1 \| 1 | `DUPLICATE_KEY` |
| 4 | sku | (empty) | `REQUIRED_EMPTY` |
| 4 | qty | x | `INVALID_INTEGER` |
| 4 | price | 7.5 | `INVALID_DECIMAL` |
| 4 | ordered | 31/02/2026 | `INVALID_DATE` |

Row numbers count the header as row 1.
