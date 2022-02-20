Welcome to the BookManegementer wiki!
# このプログラムの目的
研究室の本を管理したい。  
プログラミングの実践をしたい。  
# 開発環境
Python3  
ライブラリのSQlite3  
## SQlite3の構文
Pythonプログラムでの操作  
`import sqlite3`普通にインポート  
`conn = sqlite3.connect('example.db')`データベースの作成  
`cur = conn.cursor()`よくわからんがカーソルをという変数に置き換える。簡略化のためと思われる。  
`cur.execute('''CREATE TABLE stocks(id real, book_id real, name text)''')`テーブルの列を指定、stocksが今回のテーブルの名前、その後の括弧の中は列の名前、その型となっている。  
`conn.commit()`  
`conn.close()`commitで変更を保存、closeでデータベースを閉じる。  
`cur.execute("INSERT INTO stocks VALUES (?,?,?)",(1,2345,"スタンフォード式"))`行の追加、クエリの全文を入力するのは危険らしく、?を使って具体的な変数のみを扱う。  
`cur.execute("SELECT * FROM stocks WHERE isbn = ?", (input_value,))`stocksというテーブルの中からisbn列の指定のものを取り出す。  
`cur.fetchone()`該当する行1つの取り出し。もう一度使うと2つ目に移行。
コマンドラインでは  
`sqlite データベース名.db`で操作モードに変わる。  
`.quit`で操作画面を終了、コマンドラインに戻る。  
`.tables`でテーブル名を表示  
`.schema テーブル名`でテーブルのデータ型を表示  

## 本の情報の入手
こちらのサイトのコードを写した。https://expy-style.net/python/isbn-ndl-api/  
国立図書館のAPIを使うことで本の情報を入手できる。

## バーコードの種類
ISBNという国際規格があるみたい。日本ではそれにもう1つのバーコードを加えて規格化している。