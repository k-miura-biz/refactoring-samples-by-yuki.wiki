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

## テーブル一つのインポート

対象のテーブルが無い状態で…

```
db2 IMPORT FROM [IXF形式ファイル] OF IXF REPLACE_CREATE INTO [作りたいテーブル名]
```

既存のテーブルにデータだけ流し込みたい場合

```
db2 IMPORT FROM [IXF形式ファイル] OF IXF INSERT INTO [流し込みたいテーブル名]
```


## テーブル一つのエクスポート

```
db2 EXPORT TO [IXF形式ファイル] OF IXF [取り出すSQL]
```

