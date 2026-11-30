# PDF・署名

PDF 生成・電子署名の付与・検証を行うメソッド群。

---

## PDF 生成

### `toPdf(htmlTemplate, filename?)`

```typescript
toPdf(htmlTemplate: string, filename?: string): Promise<boolean>
```

vte.cx の PDF スタイルシート（HTML 形式のテンプレート）から PDF を生成し、`response()` で返すレスポンスに書き出す。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `htmlTemplate` | `string` | PDF スタイルシート（vte.cx の PDF 用の HTML 形式） |
| `filename` | `string?` | ダウンロード時のファイル名（省略可） |

```typescript
await vtecxnext.toPdf(template, 'invoice.pdf')
return vtecxnext.response()
```

---

### `putPdf(uri, htmlTemplate)`

```typescript
putPdf(uri: string, htmlTemplate: string): Promise<Entry[]>
```

PDF を生成し、指定したキーにコンテンツとして登録する（レスポンスには書き出さない）。

```typescript
await vtecxnext.putPdf('/files/invoice/A100.pdf', template)
```

---

## 電子署名

### `putSignature(uri, revision?)`

```typescript
putSignature(uri: string, revision?: number): Promise<Entry>
```

指定した URI のエントリに電子署名を付与する。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `uri` | `string` | 署名対象エントリの URI |
| `revision` | `number?` | リビジョン（楽観的排他制御。省略可） |

---

### `putSignatures(feed)`

```typescript
putSignatures(feed: Entry[]): Promise<Entry[]>
```

feed で指定した複数エントリに電子署名を一括で付与する。

---

### `deleteSignature(uri, revision?)`

```typescript
deleteSignature(uri: string, revision?: number): Promise<boolean>
```

指定した URI のエントリの署名を削除する。

---

### `checkSignature(uri)`

```typescript
checkSignature(uri: string): Promise<boolean>
```

指定した URI のエントリの署名を検証する。署名が正しければ `true` を返す。**署名が不正な場合は `false` ではなく、412（`The signature is invalid.`）の `VtecxNextError` をスローする。** エントリを参照する権限がない場合は 403。

```typescript
let isValid = false
try {
  isValid = await vtecxnext.checkSignature('/files/contract/001')
} catch (e) {
  if (!(isVtecxNextError(e) && e.status === 412)) throw e
}
```
