# Passkey

Passkey（WebAuthn）の登録・ログイン・一覧・削除を行うメソッド群。

- Passkey は、パスワード・RXID・ソーシャルログインと並ぶ**独立したログイン方法**（パスワードレス）。Passkey を登録しても、パスワードでのログインはそのまま使える。
- Passkey でログインした場合、2 段階認証（TOTP）は行わない（端末の所持と生体認証/PIN による多要素認証のため）。
- 登録内容の検証・ログイン時の署名検証は vte.cx が行う。vtecxnext とアプリは、ブラウザと vte.cx の間でデータを中継するだけ。

---

## 前提

### Passkey を登録できるユーザー

- **ログイン済み**で、**メールアドレスが登録されている**ユーザーのみ登録できる。登録時に、メールアドレス宛の確認コードで本人確認を行う（セッションを奪われた場合に、攻撃者の Passkey を登録されないようにするため）。
- メールアドレスは `/_user/{uid}` の `contributor` の `email`。アカウントがメールアドレスのユーザーは、通常すでに登録されている。
- メールアドレスがないユーザー（管理者がメールアドレス形式でないアカウントで登録したユーザー、ソーシャルログインのユーザーなど）は、先にメールアドレスを登録する。
  - アカウントを変えずに登録する: [`changeemail`](user.md#メールアドレス登録変更)
  - ソーシャルログインのユーザー: [`mergeOAuthUserLine`](oauth.md#mergeoauthuserlinewsse)（既存ユーザーとの紐付け）、または [`changeaccount`](user.md#アカウント変更) を推奨
- **メールアドレスを変更した直後は、一定時間 Passkey を登録できない**（既定 24 時間。`_passkey.email.change.wait.hour`）。初めてメールアドレスを登録した場合は制限されない。

### サービス設定（`/_settings/properties`）

| キー | 内容 | 既定値 |
| --- | --- | --- |
| `_passkey.origin.{連番}` | 許可する origin（ブラウザに表示されるページのスキーム + ホスト + ポート）。複数指定可。**必須**（未設定の場合、登録・ログインはエラー） | なし |
| `_passkey.rp_id` | RP ID（Passkey を紐付けるドメイン）。origin のホスト名と同じか、その親ドメインにする | `{サービス名}.vte.cx` |
| `_passkey.rp_name` | 登録時に端末に表示されるサービス名 | サービス名 |
| `_passkey.disabled` | Passkey を使わない場合 `true`（各メソッドがエラーになる。登録済みの Passkey でもログインできない） | `false` |
| `_passkey.max` | 1 ユーザーが登録できる Passkey の数の上限 | `10` |
| `_passkey.challenge.expire.sec` | 登録・ログインオプションの有効時間（秒） | `300` |
| `_passkey.loginoptions.limit` | 同じ IP アドレスからのログインオプション取得の上限（1 分あたりの回数） | `30` |
| `_passkey.email.change.wait.hour` | メールアドレス変更後、Passkey を登録できるようになるまでの時間（時間）。`0` で制限しない | `24` |

確認コードの桁数などは、アカウント変更と共通の設定（`_verify.code.length`、`_enable.alphabet.verify`、`_verify.failed.count`）を使う。

**vtecxnext を使う場合、ブラウザに表示されるのは Next.js のドメインなので、RP ID と origin には Next.js のドメインを指定する。**

```text
_passkey.rp_id=example.com
_passkey.origin.1=https://example.com
_passkey.origin.2=https://www.example.com
```

- 開発環境では `http://localhost:3000` を origin に指定できる（この場合 `_passkey.rp_id=localhost`）。
- **RP ID を変更すると、登録済みの Passkey はすべて使えなくなる。** 本番の RP ID は最初に決めて変えない。

### 確認コードメール（`/_settings/passkeyverify`）

`passkeySendVerifyCode` で送るメールの件名・本文。`passkeySendVerifyCode` の引数で指定しない場合はこの設定を使う。どちらもない場合はエラー。

```xml
<entry>
  <link href="/_settings/passkeyverify" rel="self"/>
  <title>Passkey 登録の確認コード</title>
  <summary>アカウント ${ACCOUNT} の Passkey 登録の確認コードです。

${VERIFY}</summary>
</entry>
```

| 変数 | 内容 |
| --- | --- |
| `${VERIFY}` | 確認コード |
| `${ACCOUNT}` | アカウント（同じメールアドレスを複数のアカウントで使っている場合の区別用） |

---

## 登録

登録は「確認コード送信 → 登録オプション取得 → ブラウザで Passkey 作成 → 登録」の順に行う。

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant R as API Route
    participant V as vte.cx
    B->>R: 確認コード送信要求
    R->>V: passkeySendVerifyCode()
    V-->>B: 確認コードメール
    B->>R: 確認コード
    R->>V: passkeyRegisterOptions(verifyCode)
    V->>B: 登録オプション（JSON 文字列）
    B->>B: navigator.credentials.create()<br/>生体認証/PIN
    B->>R: 登録レスポンス（JSON 文字列）
    R->>V: createPasskey(registrationResponse, title)
    V->>B: 登録した Passkey
```

### `passkeySendVerifyCode(mail?)`

```typescript
passkeySendVerifyCode(mail?: Entry): Promise<MessageResponse>
```

ログインユーザーのメールアドレスに、Passkey 登録用の確認コードを送る。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `mail` | `Entry?` | メールの件名（`title`）・テキスト本文（`summary`）・HTML 本文（`content.______text`）。省略時は `/_settings/passkeyverify` |

次の場合はエラーになる。

- メールアドレスが登録されていない
- メールアドレスを変更した直後（メッセージに登録できるようになる日時が入る）
- 登録済みの Passkey が上限（`_passkey.max`）に達している

---

### `passkeyRegisterOptions(verifyCode)`

```typescript
passkeyRegisterOptions(verifyCode: string): Promise<string>
```

確認コードを照合し、登録オプション（WebAuthn の `PublicKeyCredentialCreationOptionsJSON`）を **JSON 文字列**で返す。ブラウザでは `PublicKeyCredential.parseCreationOptionsFromJSON()` で変換して `navigator.credentials.create()` に渡す。

- 確認コードは 1 回だけ使える。誤り・期限切れ・不一致回数の超過は 401 の `VtecxNextError`。もう一度 `passkeySendVerifyCode` から行う。
- 登録オプションの有効時間は `_passkey.challenge.expire.sec`（既定 5 分）。この間に `createPasskey` まで行う。

---

### `createPasskey(registrationResponse, title?)`

```typescript
createPasskey(registrationResponse: string, title?: string): Promise<Entry>
```

Passkey を登録する。登録した Passkey のエントリ（公開鍵を除く。形式は [`getPasskeys`](#getpasskeysaccount)）を返す。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `registrationResponse` | `string` | `navigator.credentials.create()` の結果を `toJSON()` して `JSON.stringify` した文字列 |
| `title` | `string?` | 表示名（100 文字以内）。省略時は `Passkey yyyy-MM-dd` |

---

## ログイン

ログインは未ログインの状態で呼ぶ（vtecxnext は API キーで vte.cx を呼び出す）。アカウントの入力は不要で、ユーザーは端末に保存された Passkey を選ぶ。

### `passkeyLoginOptions()`

```typescript
passkeyLoginOptions(): Promise<string>
```

ログインオプション（WebAuthn の `PublicKeyCredentialRequestOptionsJSON`）を **JSON 文字列**で返す。ブラウザでは `PublicKeyCredential.parseRequestOptionsFromJSON()` で変換して `navigator.credentials.get()` に渡す。

- 同じ IP アドレスから 1 分間に `_passkey.loginoptions.limit`（既定 30）回を超えて呼ぶと、429 の `VtecxNextError` になる。

---

### `passkeyLogin(authenticationResponse)`

```typescript
passkeyLogin(authenticationResponse: string): Promise<StatusMessage>
```

Passkey でログインし、成功するとセッションの Cookie をレスポンスに設定する。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `authenticationResponse` | `string` | `navigator.credentials.get()` の結果を `toJSON()` して `JSON.stringify` した文字列 |

**`login` と同じく、ログインに失敗しても例外はスローされない。** 戻り値の `status` で判定する。

| `status` | 意味 |
| --- | --- |
| `200` | ログイン成功（`message` は `Logged in.`） |
| `401` | 認証失敗。原因はレスポンスに含まれない（`message` は `Passkey authentication failed.` など） |

- TOTP を設定したユーザーでも `203` にはならない（Passkey ログインでは TOTP を行わない）。
- 無効（Revoked）・退会などで本登録状態でないユーザーはログインできない。
- ログイン履歴には `login:Passkey` として記録される。

---

## 一覧・削除

### `getPasskeys(account?)`

```typescript
getPasskeys(account?: string): Promise<Entry[]>
```

ログインユーザーが登録した Passkey の一覧を返す。登録がない場合は `null`。

- `account` を指定すると、そのユーザーの一覧を返す。他のユーザーを指定できるのは、ユーザー管理者（`/_group/$useradmin` のメンバー）と、対象ユーザーを登録したグループ管理者（[`revokeuser`](user.md#revokeuseraccount-isdeletegroups) を実行できるグループ管理者と同じ）。権限がない場合は 403。
- グループ管理者は、サービス管理者（`/_group/$admin`）とユーザー管理者の一覧は取得できない（403）。

返るエントリの内容:

| 項目 | 内容 |
| --- | --- |
| `link`（self） | `/_user/{uid}/passkey/{credentialId}`。最後の階層が `credentialId`（`deletePasskey` に渡す値） |
| `title` | 表示名 |
| `subtitle` | 認証器の機種を表す ID（AAGUID） |
| `summary` | JSON 文字列。`signCount`、`transports`、`backupEligible`（同期型 Passkey なら `true`）、`backupState` |
| `published` | 登録日時 |
| `updated` | 最後に使った日時 |

```typescript
const passkeys = (await vtecxnext.getPasskeys()) ?? []
const list = passkeys.map((e) => ({
  credentialId: e.link?.find((l) => l.___rel === 'self')?.___href?.split('/').pop(),
  title: e.title,
  createdAt: e.published,
  lastUsedAt: e.updated,
}))
```

---

### `deletePasskey(credentialId, account?)`

```typescript
deletePasskey(credentialId: string, account?: string): Promise<MessageResponse>
```

Passkey を 1 件削除する。存在しない場合はエラー。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `credentialId` | `string` | 削除する Passkey の credentialId。`account` に他のユーザーを指定した場合のみ `*`（そのユーザーの Passkey をすべて削除）を指定できる |
| `account` | `string?` | 対象ユーザーのアカウント。他のユーザーを指定できる条件は [`getPasskeys`](#getpasskeysaccount) と同じ（端末を紛失したユーザーの救済など） |

- ブラウザや端末側に保存された Passkey は削除されない。削除後にその Passkey でログインしようとすると認証失敗になる。ユーザーには端末側の削除も案内する。
- 対象ユーザーのログイン中のセッションは、Passkey を削除しても切れない。
- ユーザーを削除すると、そのユーザーの Passkey も削除される。
- Passkey のエントリ（`/_user/{uid}/passkey` 配下）とメールアドレス変更日時のエントリ（`/_user/{uid}/email_changed`）は、`put` や `deleteEntry` などで直接変更できない（403）。サービス管理者による削除だけは可能。

---

## Next.js での実装例

ブラウザ側はブラウザ標準の WebAuthn Level 3 の API（`parseCreationOptionsFromJSON` / `parseRequestOptionsFromJSON` / `toJSON`）を使う。対応していないブラウザも考慮する場合は `@simplewebauthn/browser` の `startRegistration` / `startAuthentication` を使ってもよい（オプションと結果の形式は同じ）。

### ブラウザ側ユーティリティ

```typescript
// lib/passkey.ts（クライアント側）
export const isPasskeySupported = (): boolean => {
  const pkc: any = typeof window !== 'undefined' ? window.PublicKeyCredential : undefined
  return !!pkc && typeof pkc.parseCreationOptionsFromJSON === 'function'
    && typeof pkc.parseRequestOptionsFromJSON === 'function'
}

/** 登録オプション（JSON 文字列）から Passkey を作成し、登録レスポンス（JSON 文字列）を返す */
export const createCredential = async (optionsJson: string): Promise<string> => {
  const pkc: any = window.PublicKeyCredential
  const publicKey = pkc.parseCreationOptionsFromJSON(JSON.parse(optionsJson))
  const credential: any = await navigator.credentials.create({ publicKey })
  return JSON.stringify(credential.toJSON())
}

/** ログインオプション（JSON 文字列）で認証し、ログインレスポンス（JSON 文字列）を返す */
export const getCredential = async (optionsJson: string): Promise<string> => {
  const pkc: any = window.PublicKeyCredential
  const publicKey = pkc.parseRequestOptionsFromJSON(JSON.parse(optionsJson))
  const credential: any = await navigator.credentials.get({ publicKey })
  return JSON.stringify(credential.toJSON())
}
```

`navigator.credentials.create()` / `get()` は、ユーザーがキャンセルすると `NotAllowedError` をスローする。

### API Route（ログイン）

```typescript
// app/api/passkey/login/route.ts
import { NextRequest } from 'next/server'
import { VtecxNext, isVtecxNextError } from '@vtecx/vtecxnext'

export const POST = async (req: NextRequest): Promise<Response> => {
  const vtecxnext = new VtecxNext(req)
  const result = vtecxnext.checkXRequestedWith()
  if (result) return result

  try {
    if (vtecxnext.getParameter('type') === 'options') {
      const options = await vtecxnext.passkeyLoginOptions()
      return vtecxnext.response(200, { options })
    }
    const { authenticationResponse } = await req.json()
    // 失敗しても例外にならない。status で判定する
    const { status, message } = await vtecxnext.passkeyLogin(authenticationResponse)
    // 成功時は vtecxnext がセッションの Cookie を Set-Cookie に設定済み
    return vtecxnext.response(status, { feed: { title: message } })
  } catch (e) {
    const status = isVtecxNextError(e) ? e.status : 500
    return vtecxnext.response(status, { feed: { title: (e as Error).message } })
  }
}
```

### ログイン画面

```tsx
'use client'
import { useRouter } from 'next/navigation'
import { isPasskeySupported, getCredential } from '@/lib/passkey'

const headers = { 'X-Requested-With': 'XMLHttpRequest', 'Content-Type': 'application/json' }

export const PasskeyLoginButton = () => {
  const router = useRouter()

  const handleLogin = async () => {
    if (!isPasskeySupported()) {
      alert('このブラウザは Passkey に対応していません')
      return
    }
    const optRes = await fetch('/api/passkey/login?type=options', { method: 'POST', headers })
    if (!optRes.ok) return alert('しばらくしてから再度お試しください')
    const { options } = await optRes.json()

    let authenticationResponse: string
    try {
      authenticationResponse = await getCredential(options)
    } catch {
      return // キャンセル（NotAllowedError）など
    }

    const res = await fetch('/api/passkey/login', {
      method: 'POST', headers, body: JSON.stringify({ authenticationResponse }),
    })
    if (res.status === 200) {
      router.push('/')
    } else {
      alert('Passkey でログインできませんでした')
    }
  }

  return <button onClick={handleLogin}>Passkey でログイン</button>
}
```

### API Route（Passkey 管理）

```typescript
// app/api/passkey/route.ts
import { NextRequest } from 'next/server'
import { VtecxNext, isVtecxNextError } from '@vtecx/vtecxnext'

const errorResponse = (vtecxnext: VtecxNext, e: unknown): Response => {
  const status = isVtecxNextError(e) ? e.status : 500
  return vtecxnext.response(status, { feed: { title: (e as Error).message } })
}

/** 一覧 */
export const GET = async (req: NextRequest): Promise<Response> => {
  const vtecxnext = new VtecxNext(req)
  const result = vtecxnext.checkXRequestedWith()
  if (result) return result
  try {
    return vtecxnext.response(200, (await vtecxnext.getPasskeys()) ?? [])
  } catch (e) {
    return errorResponse(vtecxnext, e)
  }
}

/** type=verifycode: 確認コード送信 / type=options: 登録オプション取得 / type=create: 登録 */
export const POST = async (req: NextRequest): Promise<Response> => {
  const vtecxnext = new VtecxNext(req)
  const result = vtecxnext.checkXRequestedWith()
  if (result) return result
  try {
    const type = vtecxnext.getParameter('type')
    if (type === 'verifycode') {
      return vtecxnext.response(200, await vtecxnext.passkeySendVerifyCode())
    }
    const body = await req.json()
    if (type === 'options') {
      const options = await vtecxnext.passkeyRegisterOptions(body.verifyCode)
      return vtecxnext.response(200, { options })
    }
    if (type === 'create') {
      const entry = await vtecxnext.createPasskey(body.registrationResponse, body.title || undefined)
      return vtecxnext.response(200, entry)
    }
    return vtecxnext.response(400, { feed: { title: 'invalid type' } })
  } catch (e) {
    return errorResponse(vtecxnext, e)
  }
}

/** 削除 */
export const DELETE = async (req: NextRequest): Promise<Response> => {
  const vtecxnext = new VtecxNext(req)
  const result = vtecxnext.checkXRequestedWith()
  if (result) return result
  try {
    const credentialId = vtecxnext.getParameter('credentialId') ?? ''
    return vtecxnext.response(200, await vtecxnext.deletePasskey(credentialId))
  } catch (e) {
    return errorResponse(vtecxnext, e)
  }
}
```

### Passkey 管理画面（登録の流れ）

```tsx
'use client'
import { useState } from 'react'
import { createCredential } from '@/lib/passkey'

const headers = { 'X-Requested-With': 'XMLHttpRequest', 'Content-Type': 'application/json' }
const call = async (type: string, body?: object) => {
  const res = await fetch(`/api/passkey?type=${type}`, {
    method: 'POST', headers, body: body ? JSON.stringify(body) : undefined,
  })
  const data = await res.json()
  if (!res.ok) throw new Error(data?.feed?.title ?? 'error')
  return data
}

export const PasskeyRegister = ({ onRegistered }: { onRegistered: () => void }) => {
  const [sent, setSent] = useState(false)
  const [verifyCode, setVerifyCode] = useState('')
  const [title, setTitle] = useState('')
  const [error, setError] = useState('')

  // 1. 確認コードをメールで送る
  const sendCode = async () => {
    setError('')
    try {
      await call('verifycode')
      setSent(true)
    } catch (e) {
      setError((e as Error).message) // メールアドレス未登録・変更直後など
    }
  }

  // 2. 確認コード → 登録オプション → navigator.credentials.create → 登録
  const register = async () => {
    setError('')
    try {
      const { options } = await call('options', { verifyCode })
      const registrationResponse = await createCredential(options)
      await call('create', { registrationResponse, title })
      setSent(false)
      setVerifyCode('')
      onRegistered()
    } catch (e) {
      // 確認コードの誤り・期限切れ（401）の場合は確認コード送信からやり直す
      setError((e as Error).message)
    }
  }

  return (
    <div>
      {!sent ? (
        <button onClick={sendCode}>Passkey を追加</button>
      ) : (
        <>
          <input value={verifyCode} onChange={(e) => setVerifyCode(e.target.value)} placeholder="確認コード" />
          <input value={title} onChange={(e) => setTitle(e.target.value)} placeholder="表示名（任意）" />
          <button onClick={register}>登録</button>
        </>
      )}
      {error && <p>{error}</p>}
    </div>
  )
}
```

- 確認コードを受け取ってから `createPasskey` までを、続けて行う（登録オプションの有効時間は既定 5 分）。
- 一覧は `GET /api/passkey`、削除は `DELETE /api/passkey?credentialId=...` を呼ぶ。

---

## 型定義

```typescript
type StatusMessage = {
  status: number
  message: string
}
```
