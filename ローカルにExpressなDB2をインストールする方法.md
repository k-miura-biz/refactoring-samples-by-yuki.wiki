# ローカルにDB2をインストールし開発する方法

自身のPCに、IBMが出している評価版DB2である "db2express-c" をインストールし、開発を行う方法。

##  インストール

http://www.ibm.com/developerworks/jp/offers/db2express-c/installwin_v10/

上記をみながら、4. まで進む。

その際、接続するためのユーザ(デフォルト:db2admin)と、パスワードを、
「現在、使ってるものと同じ」にすると、いろいろ考慮が減るのでよいでしょう。

##  初期設定

スタートメニューから「コマンドウィンドウ - 管理者」みたいなやつを探し出し、以下を実行。

```
db2start
db2
```

SQLが打てるコンソールになるので、以下を実行。

※以下の "db2admin"は「インストール時のユーザ名」に読み替えてください。
※スキーマの `db2admin` は「ログインユーザ名と同じ」にしないと「デフォルトスキーマとして扱ってくれない」ようなので、そうしましょう。

```
CONNECT TO SAMPLE
CREATE SCHEMA db2admin AUTHORIZATION db2admin
CREATE TABLESPACE TS_TEST_1 MANAGED BY SYSTEM USING ('D:\local_db2\TS_TEST_1')
CREATE TABLESPACE TS_TEST_2 MANAGED BY SYSTEM USING ('D:\local_db2\TS_TEST_2')
SET CURRENT SCHEMA = 'db2admin'
```

##  ローカルでつなげるかをテスト

EclipseのDBツリー・ビューで接続できるかをテスト。

- 接続文字列 : jdbc:db2://127.0.0.1:50000/sample
- 接続ユーザ : (インストール時に指定したユーザ)
- 接続スキーマ : (上記でCREATE SCHEMAしたスキーマ名)

##  Javaプログラムの設定

TODO SpringBootなどでの例を追記

```
jdbc.url=jdbc:db2://127.0.0.1:50000/sample
```
