# グループ管理

ユーザーのグループ参加・脱退・管理者操作などを行うメソッド群。

グループのフォルダ（例: `/_group/sales`）は事前に登録しておく必要がある（`folderacls.json`）。詳細は [framework.md](../framework.md#グループ管理) を参照。

- `/_group` 配下のグループと、自分で作ったグループは、エントリ（`{グループ}/{UID}`）とエイリアス（`/_user/{UID}/group/{selfid}`）があれば所属とみなされる。
- それ以外の場所のグループ（例: `/_user/{uid}/group/...` 配下のユーザー作成グループ）は、グループ管理者と参加者の両方の署名が必要。

---

## グループ参加・脱退

### `addGroup(group, selfid?)`

```typescript
addGroup(group: string, selfid?: string): Promise<Entry>
```

自分自身をグループに登録する（署名なし）。`{グループ}/{UID}` のエントリと、エイリアス `/_user/{UID}/group/{selfid}` を作る。`selfid` を省略するとグループのキーの末尾の階層になる。

- **グループのフォルダは作られない。** グループのフォルダがあらかじめ存在し、ログインユーザーがそこに登録（C）できる ACL が必要。

```typescript
await vtecxnext.addGroup('/_group/sales')
```

---

### `joinGroup(group, selfid?)`

```typescript
joinGroup(group: string, selfid?: string): Promise<Entry>
```

グループ管理者が登録・署名した `{グループ}/{UID}` のエントリに、自分のエイリアスを作って署名し、参加を確定する。エントリがない場合や、グループ管理者の署名が正しくない場合は 403。

---

### `leaveGroup(group)`

```typescript
leaveGroup(group: string): Promise<boolean>
```

自分自身をグループから脱退させる（自分のエイリアスを外す）。

---

## 管理者によるグループ操作

### `addGroupByAdmin(uids, group, selfid?)`

```typescript
addGroupByAdmin(uids: string[], group: string, selfid?: string): Promise<Entry[]>
```

指定ユーザー（複数）を署名なしでグループに参加登録する。ユーザー管理者（`/_group/$useradmin`）またはグループ管理者が実行できる。グループ管理者が指定できるのは、自分が管理するグループのメンバーだけ（それ以外は 403）。

```typescript
await vtecxnext.addGroupByAdmin(['uid1', 'uid2'], '/_group/sales')
```

---

### `leaveGroupByAdmin(uids, group)`

```typescript
leaveGroupByAdmin(uids: string[], group: string): Promise<Entry[]>
```

指定ユーザーをグループから退会させる。実行できるユーザーは `addGroupByAdmin` と同じ。

---

### `noGroupMember(uri)`

```typescript
noGroupMember(uri: string): Promise<Entry[]>
```

指定したキー配下のエントリのうち、ログインユーザーがまだ署名していないもの（未参加の招待）を取得する。

---

## グループ情報取得

### `getGroups()`

```typescript
getGroups(): Promise<string[] | null>
```

ログインユーザーが所属するグループのキーの一覧を取得する。所属がない場合は `null`。

```typescript
const groups = await vtecxnext.getGroups()
```

---

### `isGroupMember(uri)`

```typescript
isGroupMember(uri: string): Promise<boolean>
```

ログイン中のユーザーが指定グループに所属しているかどうかを返す。

```typescript
const isSales = await vtecxnext.isGroupMember('/_group/sales')
// true: 所属, false: 非所属
```

---

### `isAdmin()`

```typescript
isAdmin(): Promise<boolean>
```

ログイン中のユーザーが管理者グループ（`/_group/$admin`）に所属しているかどうかを返す。

```typescript
const isAdmin = await vtecxnext.isAdmin()
```

---

## グループ管理者

### `createGroupadmin(createGroupadminInfos)`

```typescript
createGroupadmin(createGroupadminInfos: CreateGroupadminInfo[]): Promise<MessageResponse>
```

グループ管理者を作成する。グループ名と管理者 UID の組を配列で渡す。ユーザー管理者（`/_group/$useradmin`）が実行できる。

- グループ `/_group/{グループ名}` と、管理用のグループ `/_group/$groupadmin_{グループ名}` を作り、指定したユーザーを両方に参加させる。
- グループ名は `$` で始められず、`/` も含められない。管理者に指定できるのは本登録（Activated）のユーザーだけ。
- グループ管理者は、`adduserByGroupadmin` でユーザーを登録し、そのユーザーのステータス変更・パスワード変更・削除（`user.md` 参照）、TOTP の解除（`oauth.md` 参照）、Passkey の一覧取得・削除（`passkey.md` 参照）ができる。

```typescript
type CreateGroupadminInfo = {
  group: string    // グループ名
  uids: string[]   // 管理者にする UID の配列
}
```

---

### `deleteGroupadmin(groupNames, async?)`

```typescript
deleteGroupadmin(groupNames: string[], async?: boolean): Promise<MessageResponse>
```

グループ管理者の設定を削除する。ユーザー管理者が実行できる。

- **管理用のグループ `/_group/$groupadmin_{グループ名}` だけでなく、管理対象のグループ `/_group/{グループ名}` もメンバーの登録ごと削除する。** あわせて、ユーザーのエントリに付けたグループ管理者の ACL を外す。
- `async` を `true` にすると完了を待たずに戻る。
