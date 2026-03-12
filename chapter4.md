# Chapter 4　ソート

## KNOCK 017　並び替え　データを昇順に並べる
**課題**: ORDER BY ASC。

**解答例 (SQL)**:
```sql
SELECT * FROM receipt ORDER BY amount ASC;
```

## KNOCK 018　並び替え　データを降順に並べる
**課題**: DESC。

**解答例 (SQL)**:
```sql
SELECT * FROM receipt ORDER BY amount DESC;
```

## KNOCK 019　順位　順位付けする（同一順位あり）
**課題**: RANK()。

**解答例 (SQL)**:
```sql
SELECT customer_id, amount, RANK() OVER (ORDER BY amount DESC) AS rank FROM receipt;
```

## KNOCK 020　順位　順位付けする（同一順位なし）
**課題**: DENSE_RANK()。

**解答例 (SQL)**:
```sql
SELECT customer_id, amount, DENSE_RANK() OVER (ORDER BY amount DESC) AS dense_rank FROM receipt;
```