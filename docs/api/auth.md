# 認証・セッション

ログイン状態の確認・ログイン・ログアウト・ユーザー情報取得を行うメソッド群。

---

## ログイン状態確認

### `isLoggedin()`

```typescript
isLoggedin(): Promise<boolean>
```

現在のリクエストがログイン済みかどうかを返す。

- 内部で `uid()` を呼び、**どんな理由で失敗しても `false` を返す**（通信の一時的な失敗も含む）。`false` を理由にログイン画面へ移す場合は、`uid()` を呼んでステータスで判定する（[framework.md](../framework.md#401403-レスポンスへの対応)）。

---

### `uid()`

```typescript
uid(): Promise<string>
```

ログインユーザーの UID を返す。未ログインの場合は `VtecxNextError` をスローする。ステータスは、セッションの Cookie がなければ **403**、Cookie はあるがセッションが無効（期限切れなど）なら **401**。通信に失敗した場合は `FetchError` をスローする。

```typescript
const uid = await vtecxnext.uid()
```

---

### `account()`

```typescript
account(): Promise<string>
```

ログインユーザーのアカウント名（メールアドレス）を返す。未ログインの場合は `uid()` と同じ。

---

### `service()`

```typescript
service(): Promise<string>
```

現在のサービス名を返す。未ログインの場合は `uid()` と同じ。

```typescript
const serviceName = await vtecxnext.service()
```

---

### `now()`

```typescript
now(): Promise<string>
```

vte.cx サーバーの現在日時を文字列で返す。

---

### `rxid()`

```typescript
rxid(): Promise<string>
```

ログインユーザーの RXID（一度だけ使える認証用トークン）を発行して返す。`loginWithRxid` や、メール本文の `${RXID}` と同じ種類のトークン。未ログインの場合は `uid()` と同じ。

---

### `whoami()`

```typescript
whoami(): Promise<Entry[]>
```

ログインユーザーのユーザーエントリ（`/_user/{uid}`）を返す。`title` がアカウント、`subtitle` がニックネーム、`summary` がステータス、`contributor` の `email` がメールアドレス。未ログインの場合は `uid()` と同じ。

---

## ログイン

### `login(wsse, reCaptchaToken?)`

```typescript
login(wsse: string, reCaptchaToken?: string): Promise<StatusMessage>
```

WSSE 認証情報を使ってログインし、成功するとセッションの Cookie をレスポンスに設定する。

**ログインに失敗しても例外はスローされない。** 戻り値の `status` で結果を判定する。

| `status` | 意味 |
| --- | --- |
| `200` | ログイン成功 |
| `203` | 2 段階認証（TOTP）を設定したユーザー。仮ログインの状態なので、続けて [`loginWithTotp`](#loginwithtotptotp-istrusteddevice) を呼ぶ |
| `401` | 認証失敗。パスワードの誤り、仮登録、無効（`Revoked`）などの理由は区別できない |

- 続けて失敗した回数がプロパティ `_wsse.without.captcha`（既定 2）を超えると、reCAPTCHA のトークンが必要になる（`reCaptchaToken` に指定する）。
- `401` の `message` は `Authentication error.`。失敗した回数が `_wsse.without.captcha` に達すると、理由に関わらず `Captcha required at next login.` に変わる。
- 無効（`Revoked`）にしたユーザーは、ログイン済みのセッションでも次のリクエストから 401 になる（ユーザーの状態はリクエストのたびに確認される。認証を行わない `now()` を除く）。
- 画面で「無効です」などと理由を出し分けたい場合は、アプリ側で記録しているユーザーの状態で判定する。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `wsse` | `string` | WSSE 認証情報 |
| `reCaptchaToken` | `string?` | reCAPTCHA トークン（省略可） |

---

### `loginWithRxid(rxid)`

```typescript
loginWithRxid(rxid: string): Promise<StatusMessage>
```

RXID を使ってセッションを確立する。パスワードリセットフローや仮登録完了フローで使用。`login` と同じく、失敗しても例外はスローされず `status` で判定する。

```typescript
const rxid = vtecxnext.getParameter('_RXID') ?? ''
await vtecxnext.loginWithRxid(rxid)
```

---

### `loginWithTotp(totp, isTrustedDevice)`

```typescript
loginWithTotp(totp: string, isTrustedDevice: boolean): Promise<StatusMessage>
```

TOTP（ワンタイムパスワード）を使ってログインする。多要素認証（MFA）フローで使用。`login` が `203` を返した後に、同じセッション（Cookie）で呼ぶ。失敗しても例外はスローされず `status` で判定する。

- 成功すると `200`。**ワンタイムパスワードが誤っている場合は `401` ではなく、再び `203` が返る**（仮ログインのまま）。
- `loginWithTotp` が成功するまでは仮ログインの状態で、ログインしていない扱いになる。ほかのメソッドは `status` が 203 の `VtecxNextError` をスローし、`isLoggedin()` は `false` を返す（認証を行わない `now()` を除く）。
- 信頼済みデバイスの有効期間は [oauth.md](oauth.md#信頼済みデバイス) を参照。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `totp` | `string` | ワンタイムパスワード |
| `isTrustedDevice` | `boolean` | 信頼済みデバイスとして登録するか |

---

### `loginWithWsseApiKey(wsse)`

```typescript
loginWithWsseApiKey(wsse: string): Promise<StatusMessage>
```

API キーを使った WSSE（`X-WSSE-APIKEY` ヘッダ）でログインする。`login` と同じく、失敗しても例外はスローされず `status` で判定する。

---

### `passkeyLoginOptions()` / `passkeyLogin(authenticationResponse)`

Passkey でログインする。`passkeyLoginOptions` でログインオプションを取得し、ブラウザの `navigator.credentials.get()` の結果を `passkeyLogin` に渡す。`passkeyLogin` は `login` と同じく、失敗しても例外はスローされず `status` で判定する（TOTP を設定したユーザーでも `203` にはならない）。

詳細・登録方法・実装例は [passkey.md](passkey.md) を参照。

---

## ログアウト

### `logout()`

```typescript
logout(): Promise<StatusMessage>
```

現在のセッションをログアウトする。

---

## 型定義

```typescript
type StatusMessage = {
  status: number
  message: string
}
```
