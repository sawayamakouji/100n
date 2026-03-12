# Chapter 6　副問合せ

## KNOCK 034　検索結果からのサブクエリ　検索結果から集計する
**課題**: サブクエリで集計。

**解答例 (SQL)**:
```sql
SELECT AVG(sub.total) FROM (SELECT customer_id, SUM(amount) AS total FROM receipt GROUP BY customer_id) AS sub;
```

## KNOCK 035　条件指定でのサブクエリ　検索結果を条件指定に使った副問合せを行う
**課題**: INやEXISTSを使ったサブクエリ。

**解答例 (SQL)**:
```sql
SELECT * FROM customer WHERE customer_id IN (SELECT DISTINCT customer_id FROM receipt WHERE amount > 1000);
```