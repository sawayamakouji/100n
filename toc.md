# データサイエンス100本ノック（構造化データ加工編）目次

## Part 1　データサイエンス100本ノック（構造化データ加工編）とは何か
- [1.1　データサイエンティストが必要とされる社会背景](part1.md#11)
- [1.2　100本ノックの狙い](part1.md#12)
- [1.3　100本ノックのの問題構成とその意図](part1.md#13)
- [1.4　100本ノックの提供コンテンツ](part1.md#14)
- [1.5　本書の見方](part1.md#15)

## Part 2　100本ノック環境のセットアップと利用方法
- [2.1　100 本ノック環境について](part2.md#21)
- [2.2　100本ノック環境を動かすために必要なリソースやソフトウェア](part2.md#22)
- [2.3　Dockerのインストール](part2.md#23)
- [2.4　Docker Desktopの起動](part2.md#24)
- [2.5　100本ノック環境の取得](part2.md#25)
- [2.6　100本ノック環境の起動](part2.md#26)

## Part 3　データサイエンス100 本ノック（構造化データ加工編）
### Chapter 1　列に対する操作
- [KNOCK 001　全項目指定　全項目を指定行数抽出する](chapter1.md#knock001)
- [KNOCK 002　列指定　特定の列を抽出する](chapter1.md#knock002)
- [KNOCK 003　列名変更　指定列の列名を変更する](chapter1.md#knock003)

### Chapter 2　行に対する操作
- [KNOCK 004　単一条件　特定条件に合致する行を抽出（=、>、<）](chapter2.md#knock004)
- [KNOCK 005　複数条件　複数条件に合致する行を抽出する①](chapter2.md#knock005)
- [KNOCK 006　複数条件　複数条件に合致する行を抽出する②](chapter2.md#knock006)
- [KNOCK 007　範囲指定　複数条件に合致する行を抽出する③](chapter2.md#knock007)
- [KNOCK 008　不一致　特定条件に合致しない行を抽出する（!=）](chapter2.md#knock008)
- [KNOCK 009　補集合　ド・モルガンの法則で書き換える](chapter2.md#knock009)

### Chapter 3　あいまい条件
- [KNOCK 010　前方一致　データの前方一致で条件指定する](chapter3.md#knock010)
- [KNOCK 011　後方一致　データの後方一致で条件指定する](chapter3.md#knock011)
- [KNOCK 012　部分一致　データの部分一致で条件指定する](chapter3.md#knock012)
- [KNOCK 013　前方一致　正規表現の前方一致で条件指定する](chapter3.md#knock013)
- [KNOCK 014　後方一致　正規表現の後方一致で条件指定する](chapter3.md#knock014)
- [KNOCK 015　部分一致　正規表現の部分一致で条件指定する](chapter3.md#knock015)
- [KNOCK 016　フォーマット一致　特定のデータ書式で条件指定する](chapter3.md#knock016)

### Chapter 4　ソート
- [KNOCK 017　並び替え　データを昇順に並べる](chapter4.md#knock017)
- [KNOCK 018　並び替え　データを降順に並べる](chapter4.md#knock018)
- [KNOCK 019　順位　順位付けする（同一順位あり）](chapter4.md#knock019)
- [KNOCK 020　順位　順位付けする（同一順位なし）](chapter4.md#knock020)

### Chapter 5　集計
- [KNOCK 021　カウント　データの件数をカウントする](chapter5.md#knock021)
- [KNOCK 022　カウント　データのユニーク件数をカウントする](chapter5.md#knock022)
- [KNOCK 023　合計　対象データの合計値を算出する](chapter5.md#knock023)
- [KNOCK 024　Max/Min　対象データの最大値を求める](chapter5.md#knock024)
- [KNOCK 025　Max/Min　対象データの最小値を求める](chapter5.md#knock025)
- [KNOCK 026　Max/Min　集計結果に対する条件指定で絞り込む](chapter5.md#knock026)
- [KNOCK 027　統計量　対象データの平均値を求める](chapter5.md#knock027)
- [KNOCK 028　統計量　対象データの中央値を求める](chapter5.md#knock028)
- [KNOCK 029　統計量　対象データの最頻値を求める](chapter5.md#knock029)
- [KNOCK 030　統計量　対象データの分散を求める](chapter5.md#knock030)
- [KNOCK 031　統計量　対象データの標準偏差を求める](chapter5.md#knock031)
- [KNOCK 032　統計量　データのパーセンタイル値を求める](chapter5.md#knock032)
- [KNOCK 033　統計量　統計量に対する条件指定で絞り込む](chapter5.md#knock033)

### Chapter 6　副問合せ
- [KNOCK 034　検索結果からのサブクエリ　検索結果から集計する](chapter6.md#knock034)
- [KNOCK 035　条件指定でのサブクエリ　検索結果を条件指定に使った副問合せを行う](chapter6.md#knock035)

### Chapter 7　結合
- [KNOCK 036　内部結合　トランザクションとマスタを内部結合する](chapter7.md#knock036)
- [KNOCK 037　内部結合　マスタ同士を内部結合する](chapter7.md#knock037)
- [KNOCK 038　左外部結合　左外部結合でデータを残す](chapter7.md#knock038)
- [KNOCK 039　完全外部結合　完全外部結合ですべてのレコードを残す](chapter7.md#knock039)
- [KNOCK 040　クロス結合　クロス結合ですべてのレコードの組合せを作成する](chapter7.md#knock040)
- [KNOCK 041　自己結合による時系列のずらし　n件前のデータを結合する](chapter7.md#knock041)
- [KNOCK 042　自己結合による時系列のずらし　過去n件のデータを結合する](chapter7.md#knock042)

### Chapter 8　縦横変換
- [KNOCK 043　縦から横への変換　縦持ちデータを横持ちデータに変換する](chapter8.md#knock043)
- [KNOCK 044　横から縦への変換　横持ちデータを縦持ちデータに変換する](chapter8.md#knock044)

### Chapter 9　データ変換
- [KNOCK 045　日付型からの変換　日付型データを文字列データに変換する](chapter9.md#knock045)
- [KNOCK 046　日付型への変換　文字データを日付型データに変換する](chapter9.md#knock046)
- [KNOCK 047　日付型への変換　数値データを日付型データに変換する](chapter9.md#knock047)
- [KNOCK 048　日付型への変換　エポック秒（UNIX時間）を日付型データに変換する](chapter9.md#knock048)
- [KNOCK 049　日付要素の取り出し　日付データから特定の年だけ取り出す](chapter9.md#knock049)
- [KNOCK 050　日付要素の取り出し　日付データから特定の月だけ取り出す](chapter9.md#knock050)
- [KNOCK 051　日付要素の取り出し　日付データから特定の日だけ取り出す](chapter9.md#knock051)
- [KNOCK 052　二値化　数値データを二値（0と1）データに変換する](chapter9.md#knock052)
- [KNOCK 053　二値化　文字データを二値（0と1）データに変換する](chapter9.md#knock053)
- [KNOCK 054　カテゴリ化　テキストラベルからカテゴリデータを作成する](chapter9.md#knock054)
- [KNOCK 055　カテゴリ化　数値からカテゴリデータを作成する](chapter9.md#knock055)
- [KNOCK 056　カテゴリ化　件数の少ないカテゴリを適切なカテゴリに寄せる](chapter9.md#knock056)
- [KNOCK 057　カテゴリ化　カテゴリ同士を組合せた新たなカテゴリを作成する](chapter9.md#knock057)
- [KNOCK 058　ダミー変数化　ダミー変数（0と1）に変換する（カテゴリ型→ダミー変数）](chapter9.md#knock058)

### Chapter 10　数値変換
- [KNOCK 059　 正規化（z-score）　平均0、分散1に変換する](chapter10.md#knock059)
- [KNOCK 060　 正規化（Min-Max normalization）　最小値0、最大値1に変換する](chapter10.md#knock060)
- [KNOCK 061　 対数化 　数値データを対数変換する（常用対数）](chapter10.md#knock061)
- [KNOCK 062　 対数化 　数値データを対数変換する（自然対数）](chapter10.md#knock062)

### Chapter 11　四則演算
- [KNOCK 063　四則演算　数値を引き算する](chapter11.md#knock063)
- [KNOCK 064　四則演算　数値を割り算する](chapter11.md#knock064)
- [KNOCK 065　四則演算　除算結果に対して有効桁数未満を切り捨てる](chapter11.md#knock065)
- [KNOCK 066　小数の扱い　除算結果に対して有効桁数未満を四捨五入する](chapter11.md#knock066)
- [KNOCK 067　小数の扱い　除算結果に対して有効桁数未満を切り上げる](chapter11.md#knock067)
- [KNOCK 068　小数の扱い　乗算結果に対して有効桁数未満を切り捨てる](chapter11.md#knock068)
- [KNOCK 069　集計結果の演算　集計結果から割合を計算する](chapter11.md#knock069)

### Chapter 12　日付型の計算
- [KNOCK 070　経過日数の計算　2つの日付から経過日数を計算する](chapter12.md#knock070)
- [KNOCK 071　経過日数の計算　2つの日付から経過月数を計算する](chapter12.md#knock071)
- [KNOCK 072　経過日数の計算　2つの日付から経過年数を計算する](chapter12.md#knock072)
- [KNOCK 073　経過時間の計算　2つの日付から経過時間をエポック秒で計算する](chapter12.md#knock073)
- [KNOCK 074　経過時間の計算　月曜日からの経過日数を計算する](chapter12.md#knock074)

### Chapter 13　サンプリング
- [KNOCK 075　ランダム　ランダムサンプリングを行う（単純無作為抽出）](chapter13.md#knock075)
- [KNOCK 076　層化　カテゴリの割合に応じたサンプリングを行う（層化抽出）](chapter13.md#knock076)

### Chapter 14　外れ値・異常値
- [KNOCK 077　外れ値除外　統計的に外れ値を除外する（3σ外の除外）](chapter14.md#knock077)
- [KNOCK 078　外れ値除外　統計的に外れ値を除外する（IQR1.5倍）](chapter14.md#knock078)

### Chapter 15　欠損値
- [KNOCK 079　欠損列状況確認　欠損値がある列を確認する](chapter15.md#knock079)
- [KNOCK 080　欠損レコード削除　欠損値があるレコードを削除する](chapter15.md#knock080)
- [KNOCK 081　数値補完（平均値）　平均値を用いて欠損値を補完する](chapter15.md#knock081)
- [KNOCK 082　数値補完（中央値）　中央値を用いて欠損値を補完する](chapter15.md#knock082)
- [KNOCK 083　数値補完（カテゴリごとの中央値）　カテゴリごとに算出した中央値で欠損値を補完する](chapter15.md#knock083)

### Chapter 16　除算エラー対応
- [KNOCK 084　0で代替　分母が欠損値や0の場合でも除算結果データを作成する](chapter16.md#knock084)

### Chapter 17　座標データ
- [KNOCK 085　ジオコード　郵便番号からジオコードに変換する](chapter17.md#knock085)
- [KNOCK 086　ジオコード　経度緯度から距離を計算する](chapter17.md#knock086)

### Chapter 18　名寄せ
- [KNOCK 087　完全一致　PK以外の項目を利用した名寄せを行う](chapter18.md#knock087)
- [KNOCK 088　変換データ作成　名寄変換データを作成する](chapter18.md#knock088)

### Chapter 19　データ分割
- [KNOCK 089　レコードデータ　ホールドアウト法によるデータの分割を行う](chapter19.md#knock089)
- [KNOCK 090　時系列データ　時系列データを分割する](chapter19.md#knock090)

### Chapter 20　不均衡データ
- [KNOCK 091　アンダーサンプリング　アンダーサンプリングにより不均衡データを調整する](chapter20.md#knock091)

### Chapter 21　正規化・非正規化
- [KNOCK 092　正規化　第三正規形に正規化する](chapter21.md#knock092)
- [KNOCK 093　非正規化　第三正規形から非正規化する](chapter21.md#knock093)

### Chapter 22　ファイル入出力
- [KNOCK 094　CSV出力（ヘッダ有り、コード変換なし）　ヘッダ有無と文字エンコーディングを指定し、CSVファイルを作成する①](chapter22.md#knock094)
- [KNOCK 095　CSV出力（ヘッダ有り、UTF-8→SJIS）　ヘッダ有無と文字エンコーディングを指定し、CSVファイルを作成する②](chapter22.md#knock095)
- [KNOCK 096　CSV出力（ヘッダ無し、コード変換なし）　ヘッダ有無と文字エンコーディングを指定し、CSVファイルを作成する③](chapter22.md#knock096)
- [KNOCK 097　CSV入力（ヘッダ有り、コード変換なし）　ヘッダ有無と文字エンコーディングを指定し、CSVファイルを読み込む①](chapter22.md#knock097)
- [KNOCK 098　CSV入力（ヘッダ無し、コード変換なし）　ヘッダ有無と文字エンコーディングを指定し、CSVファイルを読み込む②](chapter22.md#knock098)
- [KNOCK 099　TSV出力（ヘッダ有り、コード変換なし）　ヘッダ有無と文字エンコーディングを指定し、TSVファイルを作成する](chapter22.md#knock099)
- [KNOCK 100　TSV入力（ヘッダ有り、コード変換なし）　ヘッダ有無と文字エンコーディングを指定し、TSVファイルを読み込む](chapter22.md#knock100)

## Appendix　Dockerを利用できない場合―CSVから100 本ノック環境を構築する方法
- [A.1　SQL用のデータ読み込み方法](appendix.md#a1)
- [A.2　Python用のデータ読み込み方法](appendix.md#a2)
- [A.3　R用のデータ読み込み方法](appendix.md#a3)

## 索引
- [索引](index.md)

## 綴込付録「データサイエンス100本ノック（構造化データ加工編）ER図」
- [ER図](er_diagram.md)