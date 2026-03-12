# Chapter 3　あいまい条件

## KNOCK 010　前方一致　データの前方一致で条件指定する
**課題**: 文字列の先頭一致でフィルタ。

**解答例 (SQL)**:
```sql
SELECT * FROM customer WHERE customer_name LIKE '山%';
```

## KNOCK 011　後方一致　データの後方一致で条件指定する
**課題**: 末尾一致。

**解答例 (SQL)**:
```sql
SELECT * FROM customer WHERE customer_name LIKE '%子';
```

## KNOCK 012　部分一致　データの部分一致で条件指定する
**課題**: 任意部分一致。

**解答例 (SQL)**:
```sql
SELECT * FROM customer WHERE customer_name LIKE '%田%';
```

## KNOCK 013　前方一致　正規表現の前方一致で条件指定する
**課題**: 正規表現 ^pattern。

**解答例 (SQL)**:
```sql
SELECT * FROM customer WHERE customer_name ~ '^山';
```

## KNOCK 014　後方一致　正規表現の後方一致で条件指定する
**課題**: pattern$。

**解答例 (SQL)**:
```sql
SELECT * FROM customer WHERE customer_name ~ '子$';
```

## KNOCK 015　部分一致　正規表現の部分一致で条件指定する
**課題**: .*pattern.*。

**解答例 (SQL)**:
```sql
SELECT * FROM customer WHERE customer_name ~ '田';
```

## KNOCK 016　フォーマット一致　特定のデータ書式で条件指定する
**課題**: 日付や数値のフォーマット一致。

**解答例 (SQL)**:
```sql
SELECT * FROM receipt WHERE sales_ymd::text ~ '^[0-9]{4}[0-9]{2}[0-9]{2}$';
```