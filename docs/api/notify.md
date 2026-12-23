# メール・通知

メール送信・プッシュ通知を行うメソッド群。メッセージキューは [messagequeue.md](messagequeue.md) を参照。

---

## メール送信

### `sendMail(entry, to, cc?, bcc?, attachments?)`

```typescript
sendMail(
  entry: Entry,
  to: string[],
  cc?: string[],
  bcc?: string[],
  attachments?: string[],
): Promise<boolean>
```

メールを送信する。件名・本文は `entry` で指定する（`title` = 件名、`summary` = テキストの本文、`content` = HTML の本文）。送信元や SMTP サーバーは `/_settings/properties` のメール設定（`_mail.*`）を使う。設定がない場合や、メールアドレスの形式が正しくない場合はエラー。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `entry` | `Entry` | メールの件名・本文を含むエントリ |
| `to` | `string[]` | 送信先メールアドレスの配列 |
| `cc` | `string[]?` | CC |
| `bcc` | `string[]?` | BCC |
| `attachments` | `string[]?` | 添付する vte.cx のコンテンツのキーの配列 |

```typescript
await vtecxnext.sendMail(
  { title: 'お知らせ', summary: 'テキスト本文', content: { ______text: '<p>HTML本文</p>' } },
  ['user@example.com']
)
```

- HTML の本文に `<img src="cid:{コンテンツのキー}">` と書くと、そのコンテンツ（Content-Type が設定されているもの）を画像としてメールに埋め込む。

---

## プッシュ通知

### `pushNotification(message, to, title?, subtitle?, imageUrl?, data?)`

```typescript
pushNotification(
  message: string,
  to: string[],
  title?: string,
  subtitle?: string,
  imageUrl?: string,
  data?: {[key: string]: string},
): Promise<boolean>
```

モバイルデバイスへのプッシュ通知を送信する。FCM（Firebase Cloud Messaging）と Expo に対応する。ログインしている必要がある。

- 送信先ユーザーの端末の登録トークンは、`/_user/{uid}/push_notification` エントリの `contributor` の `uri` に `urn:vte.cx:fcm:{登録トークン}` または `urn:vte.cx:expo:{登録トークン}` の形で登録しておく（複数の端末を登録できる）。
- FCM を使う場合は、Firebase プロジェクトのサービスアカウントで接続する。認証方法は次の 2 つ。どちらでも使えるが、両方を設定した場合は `_fcm.serviceaccount` が優先される。
  - **権限借用（推奨）**: `/_settings/properties` に `_fcm.serviceaccount`（サービスアカウントのメールアドレス）と `_fcm.projectid`（Firebase プロジェクトのプロジェクト ID）を設定する。どちらも必須。あらかじめ、そのサービスアカウントに対する `roles/iam.serviceAccountTokenCreator` を `group:vtecx-group@vte.cx` に付与しておく（手順は [仕様](https://vte.cx/spec.html) の「FCMの接続設定」）。
  - **秘密鍵 JSON（非推奨）**: サービスアカウントの秘密鍵を `/_settings/firebase.json` に登録する。
- 同じエントリでバッジ数を管理し、通知のたびに加算する（バッジ数が通知に反映されるのは Expo のみ）。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `message` | `string` | 通知本文 |
| `to` | `string[]` | 送信先の配列。UID、アカウント、またはグループのキー（`/_group/{グループ名}` でメンバー全員）。**端末の登録トークンではない** |
| `title` | `string?` | 通知タイトル |
| `subtitle` | `string?` | サブタイトル（Expo のみ） |
| `imageUrl` | `string?` | 通知に表示する画像の URL（FCM のみ） |
| `data` | `{[key: string]: string}?` | 端末のアプリに渡すデータ（キーと値。値は文字列）。FCM・Expo とも送られる（下記） |

```typescript
await vtecxnext.pushNotification('メッセージが届きました', [targetUid], '新しいメッセージ')
```

`data` は FCM でも Expo でも、通知と一緒に端末へ送られる。押したときに開く画面の URL などを渡し、アプリ（ウェブなら Service Worker）が通知の `data` から読む。

```typescript
// 押したら取消依頼の画面を開かせる（Service Worker 側で data.url を見て開く）
await vtecxnext.pushNotification(
  '取消依頼が 1 件届きました',
  uids,
  '取消依頼が届きました',
  undefined,
  undefined,
  { url: '/site/shipping/cancel-requests' }
)
```

- `data` のキー `imageurl` は `imageUrl` 引数が使う（FCM では通知の画像になり、`data` には残らない）。ほかのキーに使わない。
- FCM の予約語（`from`・`message_type`、`google` や `gcm` で始まるキー）はキーに使えない。
- キーか値が空のものは送られない。

---

## メッセージキュー

`setMessageQueueStatus` / `getMessageQueueStatus` / `setMessageQueue` / `getMessageQueue` は [messagequeue.md](messagequeue.md) を参照。
