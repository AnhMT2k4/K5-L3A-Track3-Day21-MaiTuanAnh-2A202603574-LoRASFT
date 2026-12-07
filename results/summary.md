# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.18 | 0.15 | 1.00 | 947 | 9494 | live |
| base-tool-few | tool | few | 0.38 | 0.35 | 1.00 | 1922 | 10432 | live |
| base-sql-few | sql | few | 0.33 | 0.10 | 0.67 | 471 | 1511 | live |
| adapted-tool-zero | tool | zero | 0.98 | 0.95 | 1.00 | 1034 | 3038 | live |
| adapted-sql-few | sql | few | 0.38 | 0.20 | 0.87 | 471 | 1329 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.35,
  "adapted": 0.95
 },
 "tokens_per_solved": {
  "base_best": 10432,
  "adapted": 3038
 },
 "regression": {
  "contract": "sql",
  "base": 0.1,
  "adapted": 0.2,
  "delta": 0.1
 }
}
```
