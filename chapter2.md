# Chapter 2　行に対する操作

## KNOCK 004　単一条件　特定条件に合致する行を抽出（=、>、<）
**課題**: レシート明細データ（receipt）から売上金額（amount）が500以上のレコードを抽出せよ。

**解説**: WHERE句を使って条件を指定し、該当する行のみをフィルタリングする。比較演算子（=、>、<）を使って単一の条件を設定。

**解答例 (SQL)**:
```sql
SELECT * FROM receipt WHERE amount >= 500;
```

## KNOCK 005　複数条件　複数条件に合致する行を抽出する①
**課題**: レシート明細データ（receipt）から売上金額（amount）が1000以上かつ顧客ID（customer_id）が"CS"から始まるレコードを抽出せよ。

**解説**: AND演算子を使って複数の条件を組み合わせる。文字列の前方一致はLIKE演算子を使用。

**解答例 (SQL)**:
```sql
SELECT * FROM receipt WHERE amount >= 1000 AND customer_id LIKE 'CS%';
```

## KNOCK 006　複数条件　複数条件に合致する行を抽出する②
**課題**: レシート明細データ（receipt）から売上金額（amount）が100以上または数量（quantity）が5以上のレコードを抽出し、さらに店舗コード（store_cd）が"S001"のものに絞り込め。

**解説**: OR演算子とAND演算子を組み合わせ、括弧を使って優先順位を制御する。

**解答例 (SQL)**:
```sql
SELECT * FROM receipt WHERE (amount >= 100 OR quantity >= 5) AND store_cd = 'S001';
```

## KNOCK 007　範囲指定　複数条件に合致する行を抽出する③
**課題**: レシート明細データ（receipt）から売上金額（amount）が100以上500以下のレコードを抽出せよ。

**解説**: BETWEEN演算子を使って範囲を指定する。これにより、>= と <= を組み合わせた条件を簡潔に記述できる。

**解答例 (SQL)**:
```sql
SELECT * FROM receipt WHERE amount BETWEEN 100 AND 500;
```

## KNOCK 008　不一致　特定条件に合致しない行を抽出する（!=）
**課題**: レシート明細データ（receipt）から店舗コード（store_cd）が"S001"でないレコードを抽出せよ。

**解説**: <> または != 演算子を使って不一致条件を指定する。

**解答例 (SQL)**:
```sql
SELECT * FROM receipt WHERE store_cd <> 'S001';
```

## KNOCK 009　補集合　ド・モルガンの法則で書き換える
**課題**: レシート明細データ（receipt）から売上金額（amount）が100以下または数量（quantity）が5以下のレコードを除外せよ（ド・モルガンの法則を使用）。

**解説**: ド・モルガンの法則（NOT(A OR B) = NOT A AND NOT B）を使って条件を書き換える。これにより、NOT演算子を効率的に使用。

**解答例 (SQL)**:
```sql
SELECT * FROM receipt WHERE NOT (amount <= 100 OR quantity <= 5);
-- これは amount > 100 AND quantity > 5 と同等
```