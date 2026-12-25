# OAuth・TOTP

LINE OAuth 連携および TOTP（時刻ベースワンタイムパスワード）の管理を行うメソッド群。

> 対応しているソーシャルログインのプロバイダーは LINE だけ。

---

## LINE OAuth

### `oauthLine()`

```typescript
oauthLine(): Promise<boolean>
```

LINE ログインの認可フローを開始する（LINE の認可画面へリダイレクトするレスポンスを用意する）。API Route で呼び出し、`vtecxnext.response()` を返す。

- 不正なリクエストを防ぐため、vte.cx が発行した state を付ける。state はブラウザの Cookie（`VTECX_OAUTH_STATE`、HttpOnly、有効期限10分）にも保存され、コールバック時に照合される。
- `/_settings/properties` に `_oauthclient.line.client_id`、`_oauthclient.line.client_secret`、`_oauthclient.line.redirect_uri`（LINE Developers に登録したコールバック URL。`oauthCallbackLine` を呼ぶ API Route の URL）を設定しておく。設定がないと `VtecxNextError` がスローされる。

```typescript
// app/api/loginline/route.ts
export const GET = async (req: NextRequest): Promise<Response> => {
  const vtecxnext = new VtecxNext(req)
  try {
    await vtecxnext.oauthLine()  // 成功するとリダイレクト情報が保持される
    return vtecxnext.response()
  } catch (error) {
    const status = error instanceof VtecxNextError ? error.status : 503
    return vtecxnext.response(status, { feed: { title: 'LINE login failed.' } })
  }
}
```

---

### `oauthCallbackLine()`

```typescript
oauthCallbackLine(): Promise<boolean>
```

LINE ログインのコールバック処理を行い、セッションを確立する。LINE から渡される `code` / `state` はリクエスト（コンストラクタの `NextRequest`）から読み取り、Cookie の state と照合する。LINE とのトークン交換は vte.cx が行う（client_secret は Next.js 側に渡らない）。

| 戻り値 | 意味 |
| --- | --- |
| `true` | ログイン完了 |
| `false` | 2 段階認証（TOTP）が必要。続けて [`loginWithTotp`](#loginwithtotptotp-istrusteddevice) を呼び出す |

- 失敗した場合（LINE の認可画面でキャンセルした、state が一致しない、無効（Revoked）にされたユーザーなど）は `VtecxNextError` がスローされる。
- 初めてログインした LINE ユーザーは、アカウント `{LINEのユーザーID}@@line` で自動的に本登録される。LINE のユーザー ID との対応は `/_oauth/line/` 配下に記録される。
- 退会したユーザー、既存アカウントと紐付けた後に仮登録状態になっているユーザーは、ログイン時に本登録し直される。
- 戻り値に関わらず、`vtecxnext.response()` を返してセッションの Cookie をブラウザに渡すこと。

---

### `mergeOAuthUserLine(wsse)`

```typescript
mergeOAuthUserLine(wsse: string): Promise<MessageResponse>
```

LINE でログインしているユーザーを、既存の vte.cx アカウントに紐付ける手続きを始める。`wsse` には**既存アカウント**の ID とパスワードから作った WSSE を指定する。既存アカウントのメールアドレスに確認コードが送られる。

- 確認メールの本文は `/_settings/mergeoauthuser` に設定する。確認コードの桁数・照合の失敗回数の上限はプロパティ `_verify.code.length`・`_verify.failed.count` で変更できる。

---

### `mergeOAuthUserVerify(verifyCode)`

```typescript
mergeOAuthUserVerify(verifyCode: string): Promise<Entry>
```

`mergeOAuthUserLine` で送られた確認コードを照合し、紐付けを完了する。以後、セッションは既存のアカウントに切り替わる。

---

## TOTP（多要素認証）

### `getTotpLink(chs?)`

```typescript
getTotpLink(chs?: number): Promise<Entry[]>
```

2 段階認証を仮登録し、認証アプリで読み取る QR コードの URL を含むエントリを返す。`chs` で QR コード画像のサイズ（一辺のピクセル数）を指定できる。

```typescript
const totp = await vtecxnext.getTotpLink()
```

---

### `createTotp(feed)`

```typescript
createTotp(feed: LegacyFeed): Promise<MessageResponse>
```

TOTP を有効化（本登録）する。`getTotpLink` の後、認証アプリに表示されたワンタイムパスワードを `feed.title` に入れて渡す。検証に成功すると `/_user/{uid}/totp` に登録される。

```typescript
await vtecxnext.createTotp({ feed: { title: '123456' } })
```

---

### `deleteTotp(account?)`

```typescript
deleteTotp(account?: string): Promise<MessageResponse>
```

TOTP を無効化する。省略時は自分自身。

- `account` に他のユーザーを指定できるのは、ユーザー管理者（`/_group/$useradmin`）と、対象ユーザーを登録したグループ管理者（[`revokeuser`](user.md#revokeuseraccount-isdeletegroups) を実行できるグループ管理者と同じ）。権限がない場合は 403。
- グループ管理者は、サービス管理者（`/_group/$admin`）とユーザー管理者の TOTP を解除できない（403）。
- 他のユーザーの TOTP を解除すると、そのユーザーの信頼済みデバイスもすべて無効になる。端末を失くしたユーザーの TOTP を管理者が解除する場合に、失くした端末で TOTP が省略されるのを防ぐため。自分の TOTP を解除した場合は無効にならないので、必要なら [`changeTdid`](#changetdid) を呼ぶ。
- 対象ユーザーのログイン中のセッションは、解除しても切れない。
- TOTP・信頼済みデバイスのエントリ（`/_user/{uid}/totp`、`totp_temp`、`trusted_device`）は、`put` や `deleteEntry` などで直接変更できない（403）。登録・解除には専用のメソッドを使う。サービス管理者による削除だけは可能。

---

### `loginWithTotp(totp, isTrustedDevice)`

```typescript
loginWithTotp(totp: string, isTrustedDevice: boolean): Promise<StatusMessage>
```

TOTP コードを検証してログインを完了する。2 段階認証を設定したユーザーは `login` が `203`（仮認証）を返す（LINE ログインでは `oauthCallbackLine` が `false` を返す）ので、その後に同じセッション（Cookie）で呼び出す。失敗しても例外はスローされず、戻り値の `status` で判定する。

- 成功すると `200`。**ワンタイムコードが誤っている場合は `401` ではなく、再び `203` が返る**（仮ログインのまま）。
- 成功するまでは仮ログインの状態で、ほかのメソッドは `status` が 203 の `VtecxNextError` をスローする（認証を行わない `now()` を除く）。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `totp` | `string` | 認証アプリに表示されているワンタイムコード |
| `isTrustedDevice` | `boolean` | `true` にすると、この端末を信頼済みデバイスとして登録し、次回以降 TOTP を省略する |

```typescript
await vtecxnext.loginWithTotp('123456', false)
```

#### 信頼済みデバイス

`isTrustedDevice` を `true` にして成功すると、信頼済みデバイス ID（TDID）がブラウザの Cookie（`TDID`）に保存される。

- 有効期間は約 10 年。ログイン時だけでなく、ログイン中のリクエストのたびに延長される。
- TDID はユーザーごとに 1 つで、信頼済みにしたすべての端末で共通。端末ごとに解除することはできない。まとめて無効にするには [`changeTdid`](#changetdid) を使う。

---

### `changeTdid()`

```typescript
changeTdid(): Promise<MessageResponse>
```

信頼済みデバイス ID（TDID）を発行し直す。これまでに信頼済みとして登録した端末はすべて無効になる。
