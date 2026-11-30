# OAuth・TOTP

LINE OAuth 連携および TOTP（時刻ベースワンタイムパスワード）の管理を行うメソッド群。

> vte.cx サーバーには Google などのプロバイダーの処理もあるが、vtecxnext から使えるのは LINE だけ。

---

## LINE OAuth

### `oauthLine()`

```typescript
oauthLine(): Promise<boolean>
```

LINE ログインの認可フローを開始する（LINE の認可画面へリダイレクトするレスポンスを用意する）。不正なリクエストを防ぐため、vte.cx が発行した state を付ける。

- `/_settings/properties` に `_oauthclient.line.client_id`、`_oauthclient.line.client_secret`、`_oauthclient.line.redirect_uri`（LINE Developers に登録したもの）を設定しておく。設定がないとエラーになる。

---

### `oauthCallbackLine()`

```typescript
oauthCallbackLine(): Promise<boolean>
```

LINE ログインのコールバック処理を行い、セッションを確立する。LINE から渡される `code` / `state` はリクエスト（コンストラクタの `NextRequest`）から読み取られ、state を照合する。

- 初めてログインした LINE ユーザーは、アカウント `{LINEのユーザーID}@@line` で自動的に本登録される。LINE のユーザー ID との対応は `/_oauth/line/` 配下に記録される。
- 無効（Revoked）にされたユーザーはログインできない。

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

TOTP を無効化する。`account` を指定するとサービス管理者が対象ユーザーの TOTP を解除する。省略時は自分自身。

---

### `loginWithTotp(totp, isTrustedDevice)`

```typescript
loginWithTotp(totp: string, isTrustedDevice: boolean): Promise<StatusMessage>
```

TOTP コードを検証してログインを完了する。2 段階認証を設定したユーザーは `login` が `203`（仮認証）を返すので、その後に呼び出す。失敗しても例外はスローされず、戻り値の `status` で判定する。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `totp` | `string` | 認証アプリに表示されているワンタイムコード |
| `isTrustedDevice` | `boolean` | `true` にすると、この端末を信頼済みデバイスとして登録し、次回以降 TOTP を省略する |

```typescript
await vtecxnext.loginWithTotp('123456', false)
```

---

### `changeTdid()`

```typescript
changeTdid(): Promise<MessageResponse>
```

信頼済みデバイス ID（TDID）を発行し直す。これまでに信頼済みとして登録した端末はすべて無効になる。
