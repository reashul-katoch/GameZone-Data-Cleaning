| Column            | Issue                    | Magnitude | Category     | Resolution                           |
| ----------------- | ------------------------ | --------- | ------------ | ------------------------------------ |
| PURCHASE_TS       | Inconsistent date format | 10        | Solvable     | Standardized the date format         |
| PURCHASE_TS       | Missing dates            | 1         | Not solvable | Flagged for validation               |
| REFUND_TS         | Value error              | 1         | Not solvable | Retained original value              |
| USD_price         | Zero values              | 29        | Not solvable | Preserved as potential valid records |
| USD_price         | Blank values             | 5         | Not solvable | Retained for validation              |
| Marketing_channel | Blank values             | Multiple  | Solvable     | Replaced with **Unknown**            |
| Account_creation  | Blank values             | Multiple  | Solvable     | Standardized as **Unknown**          |
| Region            | Invalid value ("X.x")    | 2         | Not solvable | Flagged for review                   |
| Region            | Blank values             | 2         | Not solvable | Preserved                            |
| Country_code      | Missing values           | Multiple  | Not solvable | Retained due to lack of reference    |
| Product_Name      | Inconsistent spelling    | 61        | Solvable     | Standardized using product table     |
