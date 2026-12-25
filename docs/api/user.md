# ユーザー管理

ユーザーの登録・パスワード変更・無効化・削除などを行うメソッド群。

---

## ユーザー登録

### `adduser(adduserInfo, reCaptchaToken)`

```typescript
adduser(adduserInfo: AdduserInfo, reCaptchaToken: string): Promise<MessageResponse>
```

新規ユーザーを仮登録し、本登録用のメールを送信する。`username`（メールアドレス）と `pswd`（ハッシュ済み）は必須。**reCAPTCHA のトークンが必須**（`reCaptchaToken`）。メールの件名・本文を指定しない場合は `/_settings/adduser` の内容を使う（どちらもない場合は 412）。

```typescript
await vtecxnext.adduser(
  {
    username: 'user@example.com',
    pswd: hashedPassword,
    nickname: 'ユーザー名',
    emailSubject: '登録確認',
    emailText: '本登録URLをクリックしてください。',
    emailHtml: '<p>本登録URLをクリックしてください。</p>',
  },
  reCaptchaToken
)
```

---

### `adduserByAdmin(adduserInfos)`

```typescript
adduserByAdmin(adduserInfos: AdduserInfo[]): Promise<MessageResponse>
```

ユーザー管理者（`/_group/$useradmin`）が複数ユーザーを一括登録する。reCAPTCHA 不要。

- `username` がメールアドレスの形式なら仮登録になり、本登録用のメールを送る（件名・本文を指定しない場合は `/_settings/adduserByAdmin`）。それ以外は本登録になる。
- `pswd` を省略するとパスワードを自動生成する（メール本文の `${PASSWORD}` に入る）。

---

### `adduserByGroupadmin(adduserInfos, groupname)`

```typescript
adduserByGroupadmin(adduserInfos: AdduserInfo[], groupname: string): Promise<MessageResponse>
```

グループ管理者が複数ユーザーを登録し、指定したグループ（`groupname`）に参加させる。形式は `adduserByAdmin` と同じ（メールの既定は `/_settings/adduserByGroupadmin`）。登録したユーザーには、そのグループ管理者が操作できる ACL が付く。

---

## パスワード操作

### `passreset(adduserInfo, reCaptchaToken?)`

```typescript
passreset(adduserInfo: AdduserInfo, reCaptchaToken?: string): Promise<MessageResponse>
```

パスワードリセットメールを送信する。`adduserInfo.username` にメールアドレスを指定する。ユーザー管理者以外は **reCAPTCHA のトークンが必須**。メールの件名・本文を指定しない場合は `/_settings/passreset` の内容を使う。

---

### `changepass(newpswd, oldpswd?, passresetToken?, rxid?)`

```typescript
changepass(
  newpswd: string,
  oldpswd?: string,
  passresetToken?: string,
  rxid?: string,
): Promise<MessageResponse>
```

パスワードを変更する。2 つのフローがある。`rxid` を指定すると、その RXID で認証してから変更する（`loginWithRxid` を別に呼ばなくてよい）。

**ログイン済みフロー（現在のパスワードで変更）**

```typescript
await vtecxnext.changepass(newpswd, oldpswd)
```

**メールリセットフロー（未ログイン）**

```typescript
await vtecxnext.loginWithRxid(rxid)
await vtecxnext.changepass(newpswd, undefined, passresetToken)
```

パスワードは `getHashpass(password)`（`@vtecx/vtecxauth`）でハッシュしてから渡す。

---

### `changepassByAdmin(changepassByAdminInfos)`

```typescript
changepassByAdmin(changepassByAdminInfos: ChangepassByAdminInfo[]): Promise<MessageResponse>
```

ユーザー管理者が指定ユーザーのパスワードを変更する。グループ管理者は、自分が `adduserByGroupadmin` で登録したユーザーに対して実行できる。

---

## アカウント変更

### `changeaccount(adduserInfo)`

```typescript
changeaccount(adduserInfo: AdduserInfo): Promise<MessageResponse>
```

ログインユーザーのアカウント（メールアドレス）を `adduserInfo.username` に変更する手続きを始める。新しいメールアドレスに確認コードが送られる（メール本文は `/_settings/changeaccount`。本文の `${VERIFY}` に確認コードが入る）。

---

### `changeaccount_verify(verifyCode)`

```typescript
changeaccount_verify(verifyCode: string): Promise<MessageResponse>
```

`changeaccount()` で送信された確認コードを検証し、変更を確定する。

- メールアドレス（`contributor` の `email`）も新しいアカウントに置き換わる。[`changeemail`](#changeemailemail-mail) で別のメールアドレスを登録していた場合も、その値が置き換わる（メールアドレスが 2 つになることはない）。
- 変更前のメールアドレスがあった場合は、変更前のメールアドレス宛に変更通知メール（[`/_settings/changeemail_notice`](#メール設定)）が送られ、その後しばらく Passkey を登録できなくなる（[passkey.md](passkey.md#passkey-を登録できるユーザー)）。

---

## メールアドレス登録・変更

アカウントを変えずに、ログインユーザーのメールアドレス（`/_user/{uid}` の `contributor` の `email`）を登録・変更する。主に Passkey 登録時の確認コードの送信先として使う（[passkey.md](passkey.md)）。

- **アカウントがメールアドレスのユーザーは使えない**（エラーになる）。メールアドレスを変える場合は [`changeaccount`](#アカウント変更) を使う。
- 対象は、管理者がメールアドレス形式でないアカウントで登録したユーザーなど、アカウントを変えたくないユーザー。ソーシャルログインのユーザーは、既存ユーザーとの紐付け（[`mergeOAuthUserLine`](oauth.md#mergeoauthuserlinewsse)）か `changeaccount` を推奨（`changeemail` も使える）。
- 新しいメールアドレスに確認コードを送り、そのコードを照合して更新する（`changeaccount` と同じ 2 段階）。
- 他のユーザーと同じメールアドレスも登録できる。
- 管理者が他のユーザーのメールアドレスを変更する機能はない。

### `changeemail(email, mail?)`

```typescript
changeemail(email: string, mail?: Entry): Promise<MessageResponse>
```

新しいメールアドレスに確認コードを送る。この時点ではメールアドレスは変わらない。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `email` | `string` | 新しいメールアドレス |
| `mail` | `Entry?` | メールの件名（`title`）・テキスト本文（`summary`）・HTML 本文（`content.______text`）。省略時は `/_settings/changeemail` |

次の場合はエラーになる。

- アカウントがメールアドレス
- `email` がメールアドレスの形式でない、または現在のメールアドレスと同じ（大文字・小文字は区別しない）
- `mail` の指定も `/_settings/changeemail` の設定もない

---

### `changeemail_verify(verifyCode)`

```typescript
changeemail_verify(verifyCode: string): Promise<MessageResponse>
```

`changeemail()` で送られた確認コードを照合し、メールアドレスを更新する。成功時の `feed.title` は `Your email address has been changed.`。

- `changeemail` と同じユーザーでログインした状態で呼ぶ。
- 確認コードの誤り・期限切れ・不一致回数の超過（`_verify.failed.count`、既定 10 回）は 401 の `VtecxNextError`。
- 変更前のメールアドレスがあった場合（初めての登録でない場合）は、次のことが行われる。
  - 変更前のメールアドレス宛に変更通知メール（`/_settings/changeemail_notice`）を送る
  - 変更前のメールアドレス宛に送った Passkey 登録用の確認コードを無効にする
  - 変更後しばらく（既定 24 時間）Passkey を登録できなくなる

```typescript
// API Route の例
await vtecxnext.changeemail(email)            // 1. 確認コードを送信
await vtecxnext.changeemail_verify(verifyCode) // 2. ユーザーが入力した確認コードで更新
```

### メール設定

`/_settings/adduser` などと同じく、`/_settings` 配下のエントリとして登録する。本文中の変数は vte.cx が置き換える。

**`/_settings/changeemail`** — 確認コードメール（`changeemail` で送る）

```xml
<entry>
  <link href="/_settings/changeemail" rel="self"/>
  <title>メールアドレス変更の確認コード</title>
  <summary>アカウント ${ACCOUNT} のメールアドレス変更の確認コードです。

${VERIFY}</summary>
</entry>
```

| 変数 | 内容 |
| --- | --- |
| `${VERIFY}` | 確認コード |
| `${ACCOUNT}` | アカウント |

**`/_settings/changeemail_notice`** — 変更通知メール（`changeemail_verify`・`changeaccount_verify` で、変更前のメールアドレスに送る）

```xml
<entry>
  <link href="/_settings/changeemail_notice" rel="self"/>
  <title>メールアドレスが変更されました</title>
  <summary>アカウント ${ACCOUNT} のメールアドレスが ${EMAIL} に変更されました。
心当たりがない場合は、サービス管理者に連絡してください。</summary>
</entry>
```

| 変数 | 内容 |
| --- | --- |
| `${EMAIL}` | 変更後のメールアドレス。一部が伏せ字になる（例: `ab***@example.com`） |
| `${ACCOUNT}` | アカウント（`changeaccount` の場合は変更後のアカウント） |

- `/_settings/changeemail_notice` がない場合、変更通知は送られない。不正な変更にユーザーが気付けるよう、**Passkey を使うサービスでは設定する**。
- 通知メールの送信に失敗しても、メールアドレスの変更は成功する。

---

## ユーザー状態管理

### `userstatus(account?)`

```typescript
userstatus(account?: string): Promise<string | Entry[]>
```

ユーザーの状態を取得する。

- `account` を指定すると、そのユーザーのステータスの文字列を返す（ユーザー管理者・グループ管理者）。
- `account` を省略すると、全ユーザーのステータスのエントリの配列を返す（ユーザー管理者のみ）。

| 状態値 | 意味 |
| --- | --- |
| `Nothing` | 登録なし |
| `Interim` | 仮登録 |
| `Activated` | 本登録 |
| `Revoked` | 無効（ログイン不可） |
| `Cancelled` | 退会 |

---

### `revokeuser(account, isDeleteGroups?)`

```typescript
revokeuser(account: string, isDeleteGroups?: boolean): Promise<Entry>
```

ユーザーを無効化する（ステータスが `Revoked` になり、ログイン不可になる）。ユーザー管理者、または対象ユーザーを登録したグループ管理者が実行できる。`isDeleteGroups` を `true` にすると、参加中のグループからも外す。

- 無効にしたユーザーは、ログイン済みのセッションでも次のリクエストから 401 になる。
- **`isDeleteGroups` を `true` にすると、グループ管理者がそのユーザーを操作するための ACL も外れる。** 以後、グループ管理者は `activateuser` で有効に戻せない（ユーザー管理者は戻せる）。グループ管理者が後で有効に戻す可能性がある場合は、`isDeleteGroups` を指定しない。

---

### `revokeusers(accounts?, uids?, isDeleteGroups?)`

```typescript
revokeusers(accounts?: string[], uids?: string[], isDeleteGroups?: boolean): Promise<Entry[]>
```

複数ユーザーを一括無効化する。`isDeleteGroups` の注意点は `revokeuser` と同じ。

---

### `activateuser(account)`

```typescript
activateuser(account: string): Promise<Entry>
```

無効化されたユーザーを有効化する（ステータスを `Activated` に戻す）。実行できるユーザーは `revokeuser` と同じ。ただし、`isDeleteGroups` を `true` にして無効化したユーザーは、グループ管理者では有効化できない。

---

### `activateusers(accounts?, uids?)`

```typescript
activateusers(accounts?: string[], uids?: string[]): Promise<Entry[]>
```

複数の無効化されたユーザーを一括有効化する。

---

### `canceluser(isDeleteGroups?)`

```typescript
canceluser(isDeleteGroups?: boolean): Promise<MessageResponse>
```

ログイン中のユーザー自身が退会する（ステータスが `Cancelled` になる）。`isDeleteGroups` を `true` にすると、参加中のグループからも外す。

---

## ユーザー削除

### `deleteuser(account)`

```typescript
deleteuser(account: string): Promise<MessageResponse>
```

指定ユーザーをサービスから削除する。`account` にはアカウントか UID を指定できる。ユーザー管理者、または対象ユーザーを登録したグループ管理者が実行できる。

---

### `deleteusers(accounts?, uids?)`

```typescript
deleteusers(accounts?: string[], uids?: string[]): Promise<MessageResponse>
```

複数ユーザーを一括削除する。

---

## 型定義

```typescript
// SDK 上はすべて省略可（用途に応じて必要なフィールドを設定する）
type AdduserInfo = {
  username?: string      // メールアドレス
  pswd?: string          // パスワード（ハッシュ済み）
  nickname?: string      // ニックネーム
  emailSubject?: string  // 確認メール件名
  emailText?: string     // 確認メール本文（テキスト）
  emailHtml?: string     // 確認メール本文（HTML）
}

type ChangepassByAdminInfo = {
  uid: string            // 対象ユーザーの UID
  pswd: string           // 新しいパスワード（ハッシュ済み）
}
```
