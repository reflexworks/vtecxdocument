# コンテンツ・ファイル

バイナリファイルの保存・取得・削除・署名付き URL の発行を行うメソッド群。

> アップロード対象のデータは、`VtecxNext` のコンストラクタに `NextRequest` を渡した場合はそのリクエストボディから読み取られる。`NextRequest` を渡していない場合（バッチ・Server Action）は、`arrayBuffer`（`savefiles` は `saFormData`）で本体を渡す。**`NextRequest` を渡している場合は、`arrayBuffer` を指定してもリクエストボディが優先される。**

> アップロードと登録用の署名付き URL のメソッドは、最後の引数に `reCaptchaToken`（省略可）を取る。サービスの設定で必須にしたフォルダへ、未ログインで書き込む場合に指定する（[匿名の書き込みの制限](../framework.md#匿名の書き込みの制限回数recaptcha)）。

---

## URL 取得

### `getcontenturl(uri)`

```typescript
getcontenturl(uri: string): Promise<string>
```

コンテンツ（ファイル）の URL（`{VTECX_URL}/d{uri}`）を組み立てて返す。vte.cx には問い合わせない。

```typescript
const url = await vtecxnext.getcontenturl('/files/image/001')
```

---

## ファイルアップロード

### `savefiles(uri, bysize?, saFormData?, reCaptchaToken?)`

```typescript
savefiles(uri: string, bysize?: boolean, saFormData?: FormData, reCaptchaToken?: string): Promise<MessageResponse>
```

リクエスト（コンストラクタに渡した `NextRequest`）に含まれるマルチパートフォームデータのファイルを、指定 URI 配下に保存する。フォームの項目名がキーの末尾になる（`{uri}/{項目名}`）。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `uri` | `string` | 保存先の親 URI |
| `bysize` | `boolean?` | 画像のリサイズ版もあわせて保存するか（省略可。下記） |
| `saFormData` | `FormData?` | Server Action で受け取った `FormData`（`NextRequest` がない場合に指定） |

- `bysize` を `true` にすると、画像（jpg・png・gif）を登録したときに、プロパティ `_content.bysize.{名前}={ピクセル}` の設定ごとにリサイズした画像を `{元のファイル名}_{名前}.{拡張子}` としてあわせて登録する。
- ファイルごとに vte.cx へリクエストする。そのため、回数の制限ではファイル 1 つが 1 回と数えられ、`reCaptchaToken` を指定できるのはファイルが 1 つの場合だけ（2 つ以上は 400 をスロー）。

```typescript
const result = await vtecxnext.savefiles('/files/image')
```

---

### `savefilesBySize(uri, saFormData?, reCaptchaToken?)`

```typescript
savefilesBySize(uri: string, saFormData?: FormData, reCaptchaToken?: string): Promise<MessageResponse>
```

`savefiles(uri, true, saFormData)` 相当。画像のリサイズ版もあわせて保存する。

---

## コンテンツ操作

### `putcontent(uri, filename?, arrayBuffer?, reCaptchaToken?)`

```typescript
putcontent(uri: string, filename?: string, arrayBuffer?: ArrayBuffer, reCaptchaToken?: string): Promise<Entry[]>
```

コンテンツを指定 URI に保存（上書き）する。`NextRequest` を渡している場合はそのリクエストボディを保存する（`arrayBuffer` は使われない）。Content-Type はリクエストの `content-type` ヘッダが使われる。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `uri` | `string` | 保存先 URI |
| `filename` | `string?` | ファイル名（省略可） |
| `arrayBuffer` | `ArrayBuffer?` | 保存するコンテンツ本体（`NextRequest` がない場合に指定） |

```typescript
await vtecxnext.putcontent('/files/report/001', 'report.pdf', pdfArrayBuffer)
```

---

### `putcontentBySize(uri, arrayBuffer?, reCaptchaToken?)`

```typescript
putcontentBySize(uri: string, arrayBuffer?: ArrayBuffer, reCaptchaToken?: string): Promise<Entry[]>
```

`putcontent` で、画像のリサイズ版もあわせて保存する（`savefiles` の `bysize` と同じ）。

---

### `postcontent(parenturi, extension?, filename?, arrayBuffer?, reCaptchaToken?)`

```typescript
postcontent(
  parenturi: string,
  extension?: string,
  filename?: string,
  arrayBuffer?: ArrayBuffer,
  reCaptchaToken?: string,
): Promise<Entry[]>
```

コンテンツを新規作成する。キーは `parenturi` 配下に vte.cx が自動採番する（`extension` を指定すると末尾に `.{拡張子}` が付く）。戻り値のエントリで採番されたキーを確認できる。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `parenturi` | `string` | 親フォルダの URI |
| `extension` | `string?` | 拡張子（省略可） |
| `filename` | `string?` | ファイル名（省略可） |
| `arrayBuffer` | `ArrayBuffer?` | 保存するコンテンツ本体（`NextRequest` がない場合に指定） |

---

### `getcontent(uri)`

```typescript
getcontent(uri: string): Promise<boolean>
```

指定 URI のコンテンツを取得し、`response()` で返すレスポンスに書き出す（ヘッダも引き継ぐ）。ステータスが 200 なら `true`、コンテンツがない（204）なら `false` を返す。

```typescript
const ok = await vtecxnext.getcontent('/files/report/001')
```

---

### `deletecontent(uri)`

```typescript
deletecontent(uri: string): Promise<Entry>
```

指定 URI のコンテンツを削除する。

---

## 署名付き URL

大容量ファイルの直接アップロード・ダウンロード向け。クライアントが署名付き URL を使って直接 GCS などと通信するため、サーバーを経由しない。戻り値は `ContentSignedUrl` 型。

### `getSignedUrlToPutContent(uri, filename?, reCaptchaToken?)`

```typescript
getSignedUrlToPutContent(uri: string, filename?: string, reCaptchaToken?: string): Promise<ContentSignedUrl>
```

PUT（上書き保存）用の署名付き URL を発行する。

```typescript
const signed = await vtecxnext.getSignedUrlToPutContent('/files/video/001', 'movie.mp4')
```

---

### `getSignedUrlToPostContent(parenturi, extension?, filename?, reCaptchaToken?)`

```typescript
getSignedUrlToPostContent(
  parenturi: string,
  extension?: string,
  filename?: string,
  reCaptchaToken?: string,
): Promise<ContentSignedUrl>
```

POST（新規作成）用の署名付き URL を発行する。

---

### `getSignedUrlToGetContent(uri)`

```typescript
getSignedUrlToGetContent(uri: string): Promise<ContentSignedUrl>
```

GET（ダウンロード）用の署名付き URL を発行する。

---

## 型定義

```typescript
type ContentSignedUrl = {
  url: string    // 署名付き URL
  key: string    // 対象コンテンツのキー
}
```
