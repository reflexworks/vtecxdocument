# データ操作

エントリの取得・登録・更新・削除・ページネーションを行うメソッド群。

---

## データ取得

### `getEntry(uri, targetService?)`

```typescript
getEntry(uri: string, targetService?: string): Promise<Entry|undefined>
```

指定した URI のエントリを 1 件取得する。データが存在しない場合（204）は `null` を返す（型定義上は `undefined`。`== null` で判定する）。

```typescript
const entry = await vtecxnext.getEntry('/crm/customer/0000000001')
if (entry == null) {
  // データなし（204）
}
```

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `uri` | `string` | エントリの URI |
| `targetService` | `string?` | 連携サービス名（省略可） |

---

### `getFeed(uri, targetService?)`

```typescript
getFeed(uri: string, targetService?: string): Promise<Entry[]|undefined>
```

指定した URI 配下のエントリ一覧を取得する。データが存在しない場合（204）は `null` を返す（`== null` で判定する）。

- 1 回で返る件数には上限がある。続きがある場合は `getFeedResponse` のヘッダ `x-vtecx-nextpage` にカーソルが返る（`getFeed` では捨てられる）。全件が要る少量データは `?l=*` を付ける。
- 検索で走査した件数が上限（`_fetch.limit`、既定 50,000 件）を超えると、vte.cx は検索を打ち切り、要求した件数に足りない結果をステータス 206 で返す。このとき `getFeed` は結果を返さず、`FetchLimitExceededError` をスローする。黙って欠けた結果を返すことはない。
  - `e.nextpage`：続きのカーソル。URI に `p={カーソル}` を付けると続きを取得できる。
  - `e.entries`：打ち切りまでに取得できたエントリ（要求件数に足りない。0 件のこともある）。
  - 対策は、インデックスが効く条件で絞り込む（[framework.md](../framework.md#7-フィールドインデックスの実務的制約インデックス設定の補足)）か、`getFeedResponse` で続きを取得すること。

```typescript
import { isFetchLimitExceededError } from '@vtecx/vtecxnext'

try {
  const entries = await vtecxnext.getFeed('/crm/customer')
} catch (e) {
  if (isFetchLimitExceededError(e)) {
    // 検索結果が欠けている。条件を絞り込むよう利用者に知らせる、または e.nextpage で続きを取得する
    return vtecxnext.response(400, { feed: { title: '検索条件を絞り込んでください' } })
  }
  throw e
}
```

---

### `getFeedResponse(uri, targetService?)`

```typescript
getFeedResponse(uri: string, targetService?: string): Promise<VtecxResponse<Entry[]|undefined>>
```

`getFeed` と同様だが、ステータスコードやヘッダを含む `VtecxResponse` 形式で返す。続きのデータがある場合、`header['x-vtecx-nextpage']` にカーソルが入る。次は URI に `p={カーソル}` を付けて取得する。

- 走査件数が上限を超えて検索が打ち切られた場合も、例外をスローせず `status` が `206` で返る。`status === 206` なら結果が欠けているので、カーソルで続きを取得するか、エラーとして扱う。

---

### `count(uri, targetService?)`

```typescript
count(uri: string, targetService?: string): Promise<number | null>
```

検索条件にマッチするエントリの件数を返す。0 件の場合は `null`。1 回で数えきれない場合は、カーソルをたどって合計する（URI に `p` を指定した場合はその 1 回分だけ）。

```typescript
const total = await vtecxnext.count('/crm/customer?f&customer.status-eq-active')
```

---

### `countResponse(uri, targetService?)`

```typescript
countResponse(uri: string, targetService?: string): Promise<VtecxResponse<MessageResponse>>
```

`count` と同様だが `VtecxResponse` 形式で返す（1 回分。続きは `header['x-vtecx-nextpage']`）。

---

## データ登録・更新

### `post(feed, uri?, targetService?, reCaptchaToken?)`

```typescript
post(
  feed: Entry[],
  uri?: string,
  targetService?: string,
  reCaptchaToken?: string,
): Promise<Entry[]|MessageResponse>
```

エントリを新規登録する。キーを指定しないエントリは、`uri` 配下に vte.cx が自動採番する。すでに同じキーのエントリがある場合はエラーになる。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `feed` | `Entry[]` | 登録するエントリの配列 |
| `uri` | `string?` | 自動採番するときの親 URI（省略可） |
| `targetService` | `string?` | 連携サービス名（省略可） |
| `reCaptchaToken` | `string?` | reCAPTCHA トークン。サービスの設定で必須にしたフォルダへ、未ログインで書き込む場合に指定（[匿名の書き込みの制限](../framework.md#匿名の書き込みの制限回数recaptcha)） |

---

### `put(feed, isbulk?, parallel?, async?, targetService?, reCaptchaToken?)`

```typescript
put(
  feed: Entry[],
  isbulk?: boolean,
  parallel?: boolean,
  async?: boolean,
  targetService?: string,
  reCaptchaToken?: string,
): Promise<Entry[]|MessageResponse>
```

エントリを登録・更新する（キーがなければ登録、あれば更新）。複数エントリを 1 回の呼び出しにまとめること。1 回の呼び出しは 1 トランザクションで、全部登録されるか、1 件も登録されないかのどちらか。

```typescript
await vtecxnext.put([
  {
    link: [{ ___rel: 'self', ___href: '/crm/customer/001' }],
    customer: { name: '株式会社テスト' },
    contributor: [{ uri: 'urn:vte.cx:acl:/_group/$admin,CURD' }],
  },
])
```

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `feed` | `Entry[]` | 登録・更新するエントリの配列 |
| `isbulk` | `boolean?` | 1 トランザクションの上限（1000 件）を超える件数を送る場合に `true`（省略可） |
| `parallel` | `boolean?` | `isbulk` のとき、分割した単位を並列に実行する（省略時は直列）|
| `async` | `boolean?` | `isbulk` のとき、完了を待たずに戻る |
| `targetService` | `string?` | 連携サービス名（省略可） |
| `reCaptchaToken` | `string?` | reCAPTCHA トークン。サービスの設定で必須にしたフォルダへ、未ログインで書き込む場合に指定（[匿名の書き込みの制限](../framework.md#匿名の書き込みの制限回数recaptcha)） |

- `isbulk` を `true` にすると、**エントリを 1 件ずつ別のトランザクションで確定する**（`parallel` で並列か直列かを選ぶ）。**エントリ間の一貫性は保証されない。**
- エントリの `id` に `?_delete` を付けると、そのエントリを同じトランザクションで削除する（`deleteEntries` と同じ）。
- 未ログインでの書き込みが、サービスの設定した回数を超えると `RateLimitError`（429）をスローする。何も書き込まれない。扱い方は [util.md の isRateLimitError](util.md#isratelimiterrore) を参照。

#### 数値項目の加算（`?_increment`）

エントリの `id` に `?_increment` を指定すると、書いた数値項目（`int` / `long`）の値を差分として現在値に加算する。同じ put の他のエントリと 1 トランザクションで確定する。

```typescript
await vtecxnext.put([
  { id: '?_increment', link: [{ ___rel: 'self', ___href: '/inventory/stock/S001' }], stock: { quantity: -3 } },
  { link: [{ ___rel: 'self', ___href: '/inventory/shipment/A100' }], shipment: { item_code: 'S001', quantity: 3 } },
])
```

- 加算エントリに書けるのは `id`・`link` と加算する数値項目だけ。キー必須（`#` 不可）。put 専用（post では 400）。
- 指定しなかった項目は現在の値のまま残る。エントリが無ければ 0 から加算して登録する。
- template の範囲指定（`{0~}` など）は加算後の値で検証される。
- キーの異なる加算エントリは 1 回の put にいくつでも含められ、まとめて 1 トランザクションで確定する。**同じキーを 2 つ含めると 400（`Keys are duplicated.`）**なので、差分はキーごとに合計して 1 エントリにする。`isbulk` とは併用しない。
- 詳細・エラーは framework.md の「8.2 数値項目の加算は `?_increment`」 を参照。

---

## データ削除

### `deleteEntry(uri, revision?, targetService?)`

```typescript
deleteEntry(uri: string, revision?: number, targetService?: string): Promise<boolean>
```

指定した URI のエントリを 1 件削除する。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `uri` | `string` | 削除するエントリの URI |
| `revision` | `number?` | リビジョン番号（楽観的排他制御。省略時は強制削除） |
| `targetService` | `string?` | 連携サービス名（省略可） |

---

### `deleteEntries(feed, isbulk?, parallel?, async?, targetService?)`

```typescript
deleteEntries(
  feed: Entry[],
  isbulk?: boolean,
  parallel?: boolean,
  async?: boolean,
  targetService?: string,
): Promise<boolean>
```

複数エントリを一括削除する。各エントリの `link`（`rel="self"`）に削除するキーを指定する。

- 内部では各エントリの `id` に `?_delete` を付けて `put` する。**1 回の呼び出しは 1 トランザクション**（`isbulk` を除く）。
- エントリの `id`（`{キー},{リビジョン}`）を指定すると、リビジョンを照合する（不一致なら 409）。省略すると照合しない。

---

### `deleteFolder(uri, async?, targetService?)`

```typescript
deleteFolder(uri: string, async?: boolean, targetService?: string): Promise<boolean>
```

フォルダとその配下のエントリをすべて削除する。**1 つのトランザクションではない**ため、途中で失敗すると一部だけ削除された状態になる。`async` を `true` にすると完了を待たずに戻る。

---

### `clearFolder(uri, async?, targetService?)`

```typescript
clearFolder(uri: string, async?: boolean, targetService?: string): Promise<boolean>
```

フォルダ自体は残し、配下のエントリをすべて削除する。`deleteFolder` と同じく、1 つのトランザクションではない。

---

## ページネーション

vte.cx のページネーションは 2 ステップ方式。`getPageWithPagination` がこれを自動処理する。

- カーソルはセッションごとに保存される。未ログインのユーザーは共有の領域を使う。**アクセストークンで認証した場合はセッションが必要**（`new VtecxNext(accessToken)` の後に `init()` を呼ぶ。呼ばないと 403）。

### `getPageWithPagination(uri, num, targetService?)`

```typescript
getPageWithPagination(uri: string, num: number, targetService?: string): Promise<Entry[]|undefined>
```

`num=1` のとき自動的に `pagination()` を呼び出してカーソルを作成し、指定ページのデータを返す。データなし・存在しないページの場合は `undefined`。

- `num=1` のときに作るのは 1〜7 ページ分のカーソル。続きがある場合は、次の 7 ページ分ずつのカーソル作成を**待たずに**裏で続ける（メモリソートの場合を除く）。
- そのため、`num=1` を呼んだ直後に大きいページ番号を指定すると、まだカーソルがなく、ステータス 400（`Please make a pagination index in advance.`）の `VtecxNextError` がスローされることがある。`undefined` にはならない。

```typescript
const n = parseInt(vtecxnext.getParameter('n') ?? '1', 10)
const entries = await vtecxnext.getPageWithPagination('/crm/customer?l=25', n)
```

---

### `pagination(uri, pagerange, targetService?)`

```typescript
pagination(uri: string, pagerange: string, targetService?: string): Promise<PaginationInfo>
```

カーソルリスト（pageindex）を作成する。`pagerange` は `"{開始ページ},{終了ページ}"` の形式。

```typescript
const info = await vtecxnext.pagination('/crm/customer?l=25', '1,50')
// info.lastPageNumber: 最終ページ番号（0 = データなし）
// info.hasNext: true = 50ページ以降にもデータがある
```

---

### `getPage(uri, num, targetService?)`

```typescript
getPage(uri: string, num: number, targetService?: string): Promise<Entry[]|undefined>
```

作成済みカーソルを使って指定ページのデータを取得する。`pagination()` 実行後に使用。次の場合は 400 の `VtecxNextError` がスローされる。

- カーソルをまだ作成していないページを指定した: `Please make a pagination index in advance.`
- 最終ページを超えるページを指定した: `There is no designated page.` で始まるメッセージ（`getPageWithPagination` では、このエラーはスローされず `undefined` が返る）

---

### カーソル作成中の待ち時間

同じユーザーが同じ検索条件のカーソルを作成している間（一覧の読み込み中に再読み込みした場合など）は、サーバーが作成の完了を待つ。待ち時間の既定は約 6 秒（500 ミリ秒 × 12 回）。

| 呼び出し | カーソル作成中の動作 | 待ち時間を超えた場合 |
| --- | --- | --- |
| 1 ページ目からの `pagination()`、`getPageWithPagination(uri, 1)` | 完了を待って、カーソルを作り直す | 409（`Pagination locked.` で始まるメッセージ） |
| 2 ページ目以降からの `pagination()` | 待たずに 409（同上） | — |
| `getPage()` | 完了を待って、ページを返す。メモリソートの完了も待つ | 400（`This process is still in progress. Please wait.`） |

- 上の表はログイン済みの場合。未ログインの場合、カーソルは未ログインのユーザー全員で共有し、`pagination()` は開始ページによらず完了を待って作成済みのカーソルを使う。待ち時間を超えると 400（`This process is still in progress. Please wait.`）。
- この 409 はデータ更新の競合ではない。読み取りなので、少し待ってそのまま再実行してよい。画面には「読み込み中です。少し待ってから更新してください」のように案内する。

待ち時間は `/_settings/properties` で変更できる。件数が多く、上のエラーが頻発する場合に調整する。

| 設定（`/_settings/properties`） | 説明 | 既定値 |
| --- | --- | --- |
| `_processing.get.retry.count` | 待つ回数 | `12` |
| `_processing.get.retry.waitmillis` | 1 回あたりの待ち時間（ミリ秒） | `500` |

- 待っている間はレスポンスが返らない。長くする場合は、呼び出し元のタイムアウトより短くする。

---

## 型定義

```typescript
type VtecxResponse<T = unknown> = {
  status: number
  header: Record<string, string>
  data: T
}

type PaginationInfo = {
  lastPageNumber: number    // 最終ページ番号（0 = データなし）
  countWithinRange: number  // 指定ページ範囲内のエントリ数
  hasNext: boolean          // true = endPage を超えるデータが存在する
  isMemorysort: boolean     // メモリソートモードかどうか
}
```
