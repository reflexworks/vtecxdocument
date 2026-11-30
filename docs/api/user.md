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

---

### `revokeusers(accounts?, uids?, isDeleteGroups?)`

```typescript
revokeusers(accounts?: string[], uids?: string[], isDeleteGroups?: boolean): Promise<Entry[]>
```

複数ユーザーを一括無効化する。

---

### `activateuser(account)`

```typescript
activateuser(account: string): Promise<Entry>
```

無効化されたユーザーを有効化する（ステータスを `Activated` に戻す）。実行できるユーザーは `revokeuser` と同じ。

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
