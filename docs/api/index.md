# vtecxnext API インデックス

`@vtecx/vtecxnext` v4.0.0 の全メソッド一覧です。

公式リファレンス: https://zenn.dev/vtecx/articles/6a02ab2440ef05

---

## カテゴリ一覧

| カテゴリ | ファイル | 主なメソッド |
| --- | --- | --- |
| 認証・セッション | [auth.md](auth.md) | `uid`, `login`, `logout`, `loginWithRxid`, `isLoggedin` |
| Passkey | [passkey.md](passkey.md) | `passkeySendVerifyCode`, `passkeyRegisterOptions`, `createPasskey`, `passkeyLogin`, `getPasskeys` |
| データ操作 | [data.md](data.md) | `getEntry`, `getFeed`, `put`, `post`, `deleteEntry`, `pagination` |
| ユーザー管理 | [user.md](user.md) | `adduser`, `changepass`, `changeemail`, `revokeuser`, `deleteuser` |
| グループ管理 | [group.md](group.md) | `addGroup`, `joinGroup`, `leaveGroup`, `isGroupMember`, `isAdmin` |
| 採番・カウンタ | [counter.md](counter.md) | `allocids`, `addids`, `getids`, `setids` |
| サーバーセッション | [session.md](session.md) | `setSessionFeed`, `getSessionFeed`, `setSessionString` |
| コンテンツ・ファイル | [content.md](content.md) | `putcontent`, `getcontent`, `savefiles`, `getSignedUrlToPutContent` |
| メール・通知 | [notify.md](notify.md) | `sendMail`, `pushNotification` |
| メッセージキュー | [messagequeue.md](messagequeue.md) | `setMessageQueueStatus`, `setMessageQueue`, `getMessageQueue` |
| 外部DB連携 | [db.md](db.md) | `getBQ`, `execBQ`, `queryRDB`, `execRDB`, `postBDBQ` |
| PDF・署名 | [pdf.md](pdf.md) | `toPdf`, `putSignature`, `checkSignature` |
| OAuth・TOTP | [oauth.md](oauth.md) | `oauthLine`, `getTotpLink`, `createTotp`, `loginWithTotp` |
| ACL・エイリアス | [acl.md](acl.md) | `addacl`, `removeacl`, `addalias`, `removealias` |
| ユーティリティ | [util.md](util.md) | `checkXRequestedWith`, `response`, `getParameter`, `log`, `property`, `verifyRecaptcha` |

---

## 全メソッド索引

### 認証・セッション
`isLoggedin` / `uid` / `account` / `service` / `now` / `rxid` / `whoami` /
`login` / `loginWithWsseApiKey` / `loginWithRxid` / `loginWithTotp` / `logout`

### Passkey
`passkeySendVerifyCode` / `passkeyRegisterOptions` / `createPasskey` /
`passkeyLoginOptions` / `passkeyLogin` / `getPasskeys` / `deletePasskey`

### データ操作
`getEntry` / `getFeed` / `getFeedResponse` / `count` / `countResponse` /
`post` / `put` / `deleteEntry` / `deleteEntries` / `deleteFolder` / `clearFolder` /
`pagination` / `getPage` / `getPageWithPagination`

### ユーザー管理
`adduser` / `adduserByAdmin` / `adduserByGroupadmin` /
`passreset` / `changepass` / `changepassByAdmin` /
`changeaccount` / `changeaccount_verify` / `changeemail` / `changeemail_verify` /
`userstatus` / `revokeuser` / `revokeusers` / `activateuser` / `activateusers` /
`canceluser` / `deleteuser` / `deleteusers`

### グループ管理
`addGroup` / `addGroupByAdmin` / `joinGroup` / `leaveGroup` / `leaveGroupByAdmin` /
`noGroupMember` / `getGroups` / `isGroupMember` / `isAdmin` /
`createGroupadmin` / `deleteGroupadmin`

### 採番・カウンタ
`allocids` / `addids` / `getids` / `setids` / `rangeids` / `getRangeids`

### サーバーセッション
`setSessionFeed` / `getSessionFeed` / `deleteSessionFeed` /
`setSessionEntry` / `getSessionEntry` / `deleteSessionEntry` /
`setSessionString` / `getSessionString` / `deleteSessionString` /
`setSessionLong` / `getSessionLong` / `deleteSessionLong` / `incrementSession`

### コンテンツ・ファイル
`getcontenturl` / `savefiles` / `savefilesBySize` /
`putcontent` / `putcontentBySize` / `postcontent` / `deletecontent` / `getcontent` /
`getSignedUrlToPutContent` / `getSignedUrlToPostContent` / `getSignedUrlToGetContent`

### メール・通知
`sendMail` / `pushNotification`

### メッセージキュー
`setMessageQueueStatus` / `getMessageQueueStatus` / `setMessageQueue` / `getMessageQueue`

### 外部DB連携
`postBQ` / `deleteBQ` / `getBQ` / `execBQ` / `getBQCsv` /
`postBDBQ` / `putBDBQ` / `deleteBDBQ` /
`queryRDB` / `queryRDBCsv` / `execRDB`

### PDF・署名
`toPdf` / `putPdf` / `putSignature` / `putSignatures` / `deleteSignature` / `checkSignature`

### OAuth・TOTP
`oauthLine` / `oauthCallbackLine` / `mergeOAuthUserLine` / `mergeOAuthUserVerify` /
`getTotpLink` / `createTotp` / `deleteTotp` / `loginWithTotp` / `changeTdid`

### ACL・エイリアス
`addacl` / `removeacl` / `addalias` / `removealias`

### ユーティリティ
`getParameter` / `hasParameter` / `buffer` / `isBlank` / `null2blank` /
`checkXRequestedWith` / `setResponseHeader` / `response` / `sendMessage` /
`property` / `log` / `isVtecxNextError` / `isFetchLimitExceededError` / `isRateLimitError` / `verifyRecaptcha` /
`accesscount` / `storageusage` / `batchjobexectime` / `updateIndex` / `deleteIndex`

---

## 初期化

```typescript
import { VtecxNext } from '@vtecx/vtecxnext'

// Next.js API Route 内で初期化
const vtecxnext = new VtecxNext(req)

// Server Action（引数なし。Cookie は next/headers の cookies() を使う）
const vtecxnext = new VtecxNext()

// アクセストークンを使う処理（init() でセッションを作ってから使う）
const vtecxnext = new VtecxNext(accessToken)
await vtecxnext.init()
```

- 接続先は環境変数 `VTECX_URL`・`VTECX_SERVICENAME`・`VTECX_APIKEY` で指定する。最後の引数に `{ vtecxUrl, vtecxServiceName, vtecxApiKey }`（`VtecxNextOptions`）を渡すと、環境変数の代わりに使われる。
- すべてのリクエストで、利用者の IP アドレスを vte.cx に送る（未ログインの書き込みの回数制限に使われる）。バッチなど、利用者のリクエストがない場合は送らない。値は `x-forwarded-for` ヘッダの先頭。次の場合は `VtecxNextOptions` の `clientIp` で明示する。
  - 実行環境が `x-forwarded-for` を上書きしない場合（利用者が値を偽装できる。Vercel は上書きする）
  - 実行環境の前段に Cloudflare などの別のプロキシがある場合（先頭がプロキシの IP アドレスになることがある）
- 連携先サービスにアクセスする場合（`targetService`）は、環境変数 `SERVICEKEY_{サービス名}` にそのサービスのサービスキーを設定する。サービス名を環境変数名に使えない場合は、`SERVICELINKAGE_{n}` にサービス名、`SERVICEKEY_{n}` にサービスキーを設定する（`n` は 1〜10）。
- batchjob では、初期化済みのインスタンスが `run` に渡されるので、自分で生成しない（[batchjob.md](../batchjob.md)）。

## エラークラス

| クラス | 説明 |
| --- | --- |
| `VtecxNextError` | vte.cx がエラーを返した場合など。`status`（HTTP ステータス）と `message`（vte.cx のメッセージ）を持つ |
| `FetchError` | vte.cx との通信そのものの失敗（`VtecxNextError` を継承。`status` は 500） |
| `FetchLimitExceededError` | `getFeed` の検索が走査件数の上限を超え、結果が欠けている（`VtecxNextError` を継承。`status` は 206。`nextpage` に続きのカーソル、`entries` に取得できた分）。判定は `isFetchLimitExceededError` |
| `RateLimitError` | 未ログインでの書き込みが、サービスの設定した回数を超えた（`VtecxNextError` を継承。`status` は 429。`retryAfter` に再試行できるまでの秒数）。判定は `isRateLimitError` |

vte.cx がエラーを返すと、メソッドは値を返さずに `VtecxNextError` をスローする（`login` などのログイン系を除く）。データがない場合（204）はエラーではなく `null` を返す。

```typescript
import { isVtecxNextError } from '@vtecx/vtecxnext'

if (isVtecxNextError(e)) {
  // VtecxNextError の処理
}
```
