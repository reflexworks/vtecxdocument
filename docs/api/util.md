# ユーティリティ

リクエスト処理・レスポンス生成・ログ・プロパティ取得などの汎用メソッド群。

---

## リクエスト処理

### `checkXRequestedWith()`

```typescript
checkXRequestedWith(): Response | undefined
```

リクエストに、`X-` で始まるヘッダ（`X-Forwarded-` で始まるものを除く）か `Authorization` ヘッダがあるかを検証する（CSRF 対策）。ブラウザーから呼ぶ場合は `X-Requested-With: XMLHttpRequest` を付ける。
ない場合は 401 の `Response` を返す。ある場合は `undefined`。`NextRequest` を渡していない場合は 421 の `VtecxNextError` をスローする。

API ルートの先頭で必ず呼び出す。

```typescript
const result = vtecxnext.checkXRequestedWith()
if (result) return result
```

---

### `getParameter(name)`

```typescript
getParameter(name: string): string | undefined
```

リクエストのクエリパラメータを取得する。存在しない場合は `undefined`。`NextRequest` を渡していない場合は 421 の `VtecxNextError` をスローする。

```typescript
const rxid = vtecxnext.getParameter('_RXID') ?? ''
const page = parseInt(vtecxnext.getParameter('n') ?? '1', 10)
```

---

### `hasParameter(name)`

```typescript
hasParameter(name: string): boolean
```

指定したクエリパラメータが存在するかどうかを返す。値のないフラグ系パラメータの確認に使用。

```typescript
const isDebug = vtecxnext.hasParameter('debug')
```

---

### `buffer(readable?)`

```typescript
buffer(readable?: Readable): Promise<Uint8Array>
```

リクエストボディ（または指定した `Readable` ストリーム）を `Uint8Array` として取得する。`readable` を省略した場合はコンストラクタに渡したリクエストのボディを読み取る。

---

## レスポンス生成

### `response(status?, data?)`

```typescript
response(status?: number, data?: any): Response
```

`Response` オブジェクトを生成して返す。API ルートの最後に使用する。

```typescript
return vtecxnext.response(200, { feed: { entry: entries } })
return vtecxnext.response(401, { feed: { title: 'Unauthorized.' } })
return vtecxnext.response(204)  // データなし
```

---

### `setResponseHeader(name, value)`

```typescript
setResponseHeader(name: string, value: string): void
```

レスポンスヘッダを設定する。`response()` を呼び出す前に設定する。

```typescript
vtecxnext.setResponseHeader('Cache-Control', 'no-store')
return vtecxnext.response(200, data)
```

---

## レスポンス（feed 形式）

### `sendMessage(statusCode, message)`

```typescript
sendMessage(statusCode: number, message: string): Response
```

feed 形式のレスポンスを生成して返す。`response()` の代替で、ステータスコードとメッセージを渡す。

```typescript
return vtecxnext.sendMessage(400, 'Invalid parameter.')
```

---

## 設定・ログ

### `property(name)`

```typescript
property(name: string): Promise<string | null>
```

`/_settings/properties` に設定されたプロパティ値を取得する。設定がない場合は `null`。

```typescript
const siteKey = await vtecxnext.property('_recaptcha.sitekey')
```

---

### `log(message, title?, subtitle?)`

```typescript
log(message: string, title?: string, subtitle?: string): Promise<boolean>
```

vte.cx の `/_log` 配下にログエントリを登録する。`title`（処理の名前）のデフォルトは `'JavaScript'`、`subtitle`（レベル）のデフォルトは `'INFO'`。

- ログの `subtitle` がプロパティ `_logalert.level.pattern` の正規表現に一致すると、`_logalert.mail.address` にアラートメールを送る（本文は `/_settings/logalert`）。
- `/_log` のログは既定で 1 日を過ぎると、BigQuery の接続設定がある場合は BigQuery の `_log` テーブルへ移され、ない場合は削除される。

```typescript
await vtecxnext.log('処理完了', 'MyApp', 'INFO')
await vtecxnext.log('エラーが発生しました', 'MyApp', 'ERROR')
```

---

## reCAPTCHA検証

### `verifyRecaptcha(token, action)`

```typescript
verifyRecaptcha(token: string, action: string): Promise<RecaptchaVerifyResult>
```

reCAPTCHA トークンを検証する。アプリ独自のフォームで reCAPTCHA を確認する場合に使う。使う reCAPTCHA の種類は `/_settings/properties` の設定（`_recaptcha.sitekey` など）で決まる。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `token` | `string` | reCAPTCHA トークン |
| `action` | `string` | reCAPTCHA アクション |

戻り値の型:

```typescript
type RecaptchaVerifyResult = {
  valid: boolean
  action?: string
  reason?: string
}
```

```typescript
const result = await vtecxnext.verifyRecaptcha(token, 'submit')
if (!result.valid) {
  return vtecxnext.response(400, { feed: { title: 'reCAPTCHA verification failed.', subtitle: result.reason } })
}
```

**注意:** トークンは 1 回しか検証できない。`put` などの `reCaptchaToken` に渡すトークンは、先に `verifyRecaptcha` で検証しないこと（書き込みが 400 になる）。

---

## サービスの状況（サービス管理者のみ）

### `accesscount()`

```typescript
accesscount(): Promise<number>
```

サービスの当日のアクセス数を返す。

### `storageusage()`

```typescript
storageusage(): Promise<number>
```

サービスのコンテンツの使用量（バイト）を返す。

### `batchjobexectime()`

```typescript
batchjobexectime(): Promise<number>
```

サービスの当日のバッチジョブの累計実行時間（ミリ秒）を返す。

---

## インデックスの作り直し（サービス管理者のみ）

### `updateIndex(indexInfos)`

```typescript
updateIndex(indexInfos: IndexInfo[]): Promise<void>
```

登録済みのエントリのインデックスを作り直す。対象は、指定した親キーの**直下**のエントリだけ。インデックス定義の親キーが正規表現（例: `/crm/customer/[^/]+/history`）の場合は、該当する親キーをすべて列挙して渡す。template にインデックスを追加・変更した後に実行する。非同期で処理される。

- 親キーが 1 つのパスの定義は、template の更新で building（検索に使わない）になり、作り直しが終わると ready（検索に使う）になる。状態は `/_settings/indexstatus` で確認できる（サービス管理者のみ）。
- 親キーが正規表現の定義は状態を管理しないので、作り直すまで追加前に登録したエントリが検索結果から漏れ、完了を知る手段もない。
- 複合インデックスは `fields` に `'deal.status+deal.deal_date'` のように定義どおりに書く。構成項目だけを指定しても作り直されない。

```typescript
type IndexInfo = {
  uri?: string       // 作り直す対象の親キー。対象はその直下のエントリだけ（配下は再帰的にたどらない）
  fields?: string[]  // 対象の項目名。省略するとすべてのインデックス項目（複合インデックスを含む）
}

await vtecxnext.updateIndex([{ uri: '/crm/customer', fields: ['customer.status'] }])
```

### `deleteIndex(indexInfos)`

```typescript
deleteIndex(indexInfos: IndexInfo[]): Promise<void>
```

指定したインデックスを削除する。指定の形式は `updateIndex` と同じ。

---

## 型チェック

### `isVtecxNextError(e)`

```typescript
isVtecxNextError(e: unknown): e is VtecxNextError
```

エラーが `VtecxNextError` かどうかを判定する型ガード。

```typescript
import { isVtecxNextError } from '@vtecx/vtecxnext'

try {
  await vtecxnext.getEntry('/crm/customer/001')
} catch (e) {
  if (isVtecxNextError(e)) {
    console.error(e.status, e.message)
  }
}
```

### `isFetchLimitExceededError(e)`

```typescript
isFetchLimitExceededError(e: unknown): e is FetchLimitExceededError
```

エラーが `FetchLimitExceededError`（`getFeed` の検索結果が走査件数の上限で欠けた）かどうかを判定する型ガード。`isVtecxNextError` でも `true`（`status` は 206）になるので、先に判定する。使い方は [data.md の getFeed](data.md#getfeeduri-targetservice) を参照。

### `isRateLimitError(e)`

```typescript
isRateLimitError(e: unknown): e is RateLimitError
```

エラーが `RateLimitError`（未ログインでの書き込みが、サービスの設定した回数を超えた）かどうかを判定する型ガード。`isVtecxNextError` でも `true`（`status` は 429）になるので、先に判定する。このとき、データは何も書き込まれていない。

```typescript
import { isRateLimitError } from '@vtecx/vtecxnext'

try {
  await vtecxnext.put(feed)
} catch (e) {
  if (isRateLimitError(e)) {
    // e.retryAfter : 再試行できるまでの秒数（取得できない場合は undefined）
    return vtecxnext.response(429, { feed: { title: 'アクセスが集中しています。しばらくしてからお試しください。' } })
  }
  throw e
}
```

回数の設定は [匿名の書き込みの制限](../framework.md#匿名の書き込みの制限回数recaptcha) を参照。

---

## 文字列ユーティリティ

### `isBlank(val)`

```typescript
isBlank(val: any): boolean
```

値が `null` / `undefined` / 空文字 / 空配列のいずれかかどうかを返す（空白だけの文字列は `false`）。

```typescript
if (vtecxnext.isBlank(name)) {
  return vtecxnext.response(400, { feed: { title: 'Name is required.' } })
}
```

---

### `null2blank(val)`

```typescript
null2blank(val: string | undefined | null): string
```

`null` または `undefined` を空文字列に変換する。

```typescript
const name = vtecxnext.null2blank(entry?.customer?.name)
```
