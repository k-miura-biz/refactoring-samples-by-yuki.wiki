# DB2のエクスポートなど

## 接続情報の作成

### 接続情報作成

```
db2 CATALOG TCPIP NODE [ノード名] REMOTE [ホスト名] SERVER [ポート番号]
db2 CATALOG DATABASE [リモートサーバ上のDB名] AS [データベースエイリアス] AT NODE [ノード名]
db2 CONNECT TO [データベースエイリアス] USER [ユーザ] USING [パスワード]
db2
```


### カタログ削除

```
db2 UNCATALOG DATABASE [データベースエイリアス]
db2 UNCATALOG TCPIP NODE [ノード名]
```

## エクスポート

作業域は `d:\db2_export` というフォルダを作って行う、とします。

```
d:
cd d:\
mkdir db2_export
cd db2_export
db2move [データベースエイリアス] export -u [ユーザ]-p [パスワード] -aw
```

## インポート

事前に以下の作業が必要

- db2move.lst のテキストファイルから `DB名` の部分だけ、一括削除
- 対象となるDBからテーブルを全削除

```
d:
db2move [データベースエイリアス] import -u [ユーザ]-p [パスワード] 
```
