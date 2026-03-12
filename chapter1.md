# Chapter 1　列に対する操作

## KNOCK 001　全項目指定　全項目を指定行数抽出する
**課題**: レシート明細データ（receipt）から全項目を指定行数（10行）だけ抽出せよ。

**解説**: データの全体像を把握するために、テーブルの全列を指定した行数だけ取得する。SQLではSELECT * で全列を指定し、LIMITで行数を制限する。これにより、データの構造や内容を素早く確認できる。

**解答例 (SQL)**:
```sql
SELECT * FROM receipt LIMIT 10;
```

## KNOCK 002　列指定　特定の列を抽出する
**課題**: レシート明細データ（receipt）から顧客ID（customer_id）と売上日（sales_ymd）を抽出せよ。

**解説**: 必要な列のみを選択することで、データ量を減らし、処理を効率化する。SELECT句に列名を指定する。

**解答例 (SQL)**:
```sql
SELECT customer_id, sales_ymd FROM receipt;
```

## KNOCK 003　列名変更　指定列の列名を変更する
**課題**: レシート明細データ（receipt）から顧客ID（customer_id）を顧客ID（cid）、売上日（sales_ymd）を日付（date）に列名を変更して抽出せよ。

**解説**: 列名を変更することで、可読性を向上させる。ASキーワードを使って別名を付ける。

**解答例 (SQL)**:
```sql
SELECT customer_id AS cid, sales_ymd AS date FROM receipt;
```