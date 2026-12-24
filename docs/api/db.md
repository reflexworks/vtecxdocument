# 外部DB連携

BigQuery・RDB（リレーショナルDB）との連携を行うメソッド群。

SQL には `?` プレースホルダを使い、`values` で値を渡す。値は SDK 側でエスケープして SQL に埋め込んでから送信する（サーバー側のバインド変数ではない）。

> **BigQuery・RDB への SQL とメール送信は、ログインユーザーの ACL とは関係なく実行される。** 実行してよいユーザーかどうかは API ルートで確認してから呼ぶ。

### 検索結果の形式（`getBQ` / `execBQ` / `getBQCsv` / `queryRDB` / `queryRDBCsv`）

- JSON の場合は、行ごとのオブジェクトの配列を返す。値が `null` の列は含まれない。`parent` を指定すると、各行が `{ [parent]: { 列: 値 } }` の形になる（エントリと同じ形で扱いたい場合に使う）。
- CSV の場合は Shift_JIS（Windows-31J）で出力する。`parent` を指定すると、その文字列が CSV の 1 行目（見出し行）になる。省略すると列名が見出しになる。

---

## BigQuery（クエリ実行）

### `getBQ(sql, values?, parent?)`

```typescript
getBQ(sql: string, values?: any[], parent?: string): Promise<any>
```

BigQuery にクエリを実行し、結果を取得する（`execBQ` と同じ処理）。

- 接続先は `/_settings/properties` の `_bigquery.projectid`・`_bigquery.dataset`・`_bigquery.location`（既定 `asia-northeast1`）で決まる。
- 接続に使うサービスアカウントの認証方法は次の 2 つ。どちらでも使えるが、両方を設定した場合は `_bigquery.serviceaccount` が優先される。
  - **権限借用（推奨）**: `/_settings/properties` の `_bigquery.serviceaccount` にサービスアカウントのメールアドレスを設定する。`_bigquery.projectid` も必須。あらかじめ、そのサービスアカウントに対する `roles/iam.serviceAccountTokenCreator` を `group:vtecx-group@vte.cx` に付与しておく（手順は [仕様](https://vte.cx/spec.html) の「BigQuery接続設定」）。
  - **秘密鍵 JSON（非推奨）**: サービスアカウントの秘密鍵を `/_settings/bigquery.json` に登録する。
- 1 回のクエリで読み込めるデータ量には上限（既定 10GiB）があり、超えるとエラーになる。プロパティ `_bigquery.maximumBytesBilled`（バイト）で変更できる。

```typescript
const result = await vtecxnext.getBQ(
  'SELECT * FROM `dataset.table` WHERE status = ? LIMIT 100',
  ['active']
)
```

---

### `execBQ(sql, values?, parent?)`

```typescript
execBQ(sql: string, values?: any[], parent?: string): Promise<any>
```

BigQuery にクエリを実行する。`getBQ` と同じ処理で、戻り値も同じ。

---

### `getBQCsv(sql, values?, filename?, parent?)`

```typescript
getBQCsv(sql: string, values?: any[], filename?: string, parent?: string): Promise<boolean>
```

BigQuery クエリの結果を CSV として `response()` で返すレスポンスに書き出す。`filename` を指定するとダウンロード用のファイル名になる。

---

## BigQuery（エントリ連携）

vte.cx のエントリを BigQuery だけに書き込む（BDB には書かない）。

- テーブルは、エントリの第一階層の項目名（例: `customer`）ごとに作られる。別の名前にする場合は `tablenames` に `{ 項目名: テーブル名 }` を指定する。
- テーブルは初めて書き込むときにテンプレートの定義から自動で作られ、テンプレートに項目を追加すると列も追加される。
- テーブルには項目の列に加えて `key`・`id`・`updated`・`deleted` の列があり、**追記専用**。読み方は framework.md の「BQ テーブルの持ち方と読み方」を参照。

### `postBQ(feed, async?, tablenames?)`

```typescript
postBQ(feed: Entry[], async?: boolean, tablenames?: {[key: string]: string}): Promise<boolean>
```

エントリを BigQuery に書き込む（行を追加する）。

---

### `deleteBQ(keys, async?, tablenames?)`

```typescript
deleteBQ(keys: string[], async?: boolean, tablenames?: {[key: string]: string}): Promise<boolean>
```

指定したキー（URI）について、BigQuery に削除を表す行（`deleted = true`）を追加する。既存の行は消えない。

---

## BigQuery DB（BDBQ）

vte.cx のデータストア（BDB）に書き込み、同じ内容を BigQuery にも書き込む。BDB への書き込みには通常どおり ACL が適用される。

- **API の成功は「BDB に確定した」ことだけを意味する。** BigQuery への書き込みは後から非同期で行われる。失敗やサーバの異常終了で届かなかった分は、BDB の更新と同時に作られる `/_bdbq` の記録をもとに、定期的に送り直される。詳細は framework.md の「3.4 BDB と BQ の同時更新（BDBQ）の保証範囲」を参照。
- フォルダやグループのように、項目の値を持たないエントリは BigQuery に書けない。

### `postBDBQ(feed, uri?, tablenames?, async?, reCaptchaToken?)`

```typescript
postBDBQ(
  feed: Entry[],
  uri?: string,
  tablenames?: {[key: string]: string},
  async?: boolean,
  reCaptchaToken?: string,
): Promise<Entry[]|MessageResponse>
```

エントリをデータストアと BigQuery に新規登録する。キーのないエントリは `uri` 配下に自動採番する。`reCaptchaToken` は `post` と同じ。

戻り値は登録したエントリの配列。`async` を `true` にした場合はメッセージ（`{ feed: { title: 'Accepted.' } }`）。

---

### `putBDBQ(feed, uri?, tablenames?, async?, isbulk?, reCaptchaToken?)`

```typescript
putBDBQ(
  feed: Entry[],
  uri?: string,
  tablenames?: {[key: string]: string},
  async?: boolean,
  isbulk?: boolean,
  reCaptchaToken?: string,
): Promise<Entry[]|MessageResponse>
```

エントリをデータストアと BigQuery に登録・更新する。`isbulk` を `true` にすると 1000 件ずつに分けて実行する（全体の一貫性は保証されない）。`reCaptchaToken` は `put` と同じ。

戻り値は更新したエントリの配列。次の場合はメッセージ。

- `async` が `true`: `{ feed: { title: 'Accepted.' } }`
- `isbulk` が `true`（`async` は `false`）: `{ feed: { title: 'Updated.' } }`

---

### `deleteBDBQ(keys, tablenames?, async?)`

```typescript
deleteBDBQ(keys: string[], tablenames?: {[key: string]: string}, async?: boolean): Promise<boolean>
```

指定したキー（URI）のエントリをデータストアから削除し、BigQuery には削除を表す行を追加する。

---

## RDB（リレーショナルDB）

### `queryRDB(sql, values?, parent?)`

```typescript
queryRDB(sql: string, values?: any[], parent?: string): Promise<any>
```

RDB（PostgreSQL）に検索の SQL を実行し、結果を返す。

- 接続先は `/_settings/properties` の `_rdb.host`・`_rdb.port`・`_rdb.database`・`_rdb.user`・`_rdb.pass` で設定する。

```typescript
const rows = await vtecxnext.queryRDB(
  'SELECT * FROM customers WHERE status = ?',
  ['active']
)
```

---

### `queryRDBCsv(sql, values?, filename?, parent?)`

```typescript
queryRDBCsv(sql: string, values?: any[], filename?: string, parent?: string): Promise<boolean>
```

RDB クエリの結果を CSV として `response()` で返すレスポンスに書き出す。

---

### `execRDB(sqls, values?, async?, isbulk?)`

```typescript
execRDB(sqls: string[], values?: any[][], async?: boolean, isbulk?: boolean): Promise<any>
```

RDB に更新系の SQL（INSERT / UPDATE / DELETE / CREATE TABLE など）を実行する。`sqls` は SQL の配列、`values` はそれぞれに対応する値の配列（`sqls` と同じ長さにする）。

- 複数の SQL は **1 つのトランザクション**で実行する。
- `isbulk` を `true` にすると、SQL ごとに確定する（オートコミット。大量データの登録向き）。
- `async` を `true` にすると、実行の完了を待たずに戻る。

```typescript
await vtecxnext.execRDB(
  ['UPDATE customers SET status = ? WHERE id = ?'],
  [['inactive', customerId]]
)
```
