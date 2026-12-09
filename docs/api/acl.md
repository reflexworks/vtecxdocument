# ACL・エイリアス

エントリのアクセス権限（ACL）とエイリアス（複数パス参照）を操作するメソッド群。

> これらのメソッドは引数に**エントリの配列**を取る。各エントリの `link`（`rel="self"`）に対象エントリのキーを指定し、追加・削除する ACL は `contributor` に、エイリアスは `link`（`rel="alternate"`）に指定する。
> 通常は `put()` でエントリ登録・更新時に `contributor`（ACL）や `link` の `rel="alternate"`（エイリアス）を設定すれば足りる。以下は既存エントリの ACL／エイリアスを部分的に増減したい場合に使う。

---

## ACL 操作

### `addacl(feed)`

```typescript
addacl(feed: Entry[]): Promise<MessageResponse>
```

feed で指定したエントリに ACL を追加する。

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `feed` | `Entry[]` | 対象エントリのキーと、追加する ACL（`contributor`）を指定したエントリの配列 |

#### ACL 文字列の形式

```
urn:vte.cx:acl:/_group/$admin,CURD    ← 管理者グループにCURD権限
urn:vte.cx:acl:+,CURDE                ← ログインユーザー全員にCURDE権限
urn:vte.cx:acl:{uid},CURD             ← 特定ユーザーにCURD権限
urn:vte.cx:acl:/_group/viewer,R       ← viewerグループに読み取り権限のみ
urn:vte.cx:acl:*,R                    ← 未ログインを含む全員に読み取り権限
urn:vte.cx:acl:/_group/store_${deal.store_code}_staff,R   ← 対象エントリの deal.store_code の値のグループに読み取り権限
```

`${項目名}` は項目値 ACL。対象エントリのその項目の値で置き換えたグループで判定する（グループ指定でのみ使える。値がない・不正な値の場合は認可されない）。詳細は [framework.md](../framework.md#項目値-acl項目名) を参照。

権限の文字は `C`（作成）・`R`（読取）・`U`（更新）・`D`（削除）に加えて、次を組み合わせられる。

| 文字 | 意味 |
| --- | --- |
| `E` | サーバー側（vtecxnext 経由）のリクエストでのみ有効。ブラウザーから vte.cx への直接のリクエストには効かない |
| `O` | そのエントリ自身にだけ有効（配下のエントリには効かない） |
| `L` | 配下のエントリにだけ有効（そのエントリ自身には効かない） |

---

### `removeacl(feed)`

```typescript
removeacl(feed: Entry[]): Promise<MessageResponse>
```

feed で指定したエントリから ACL を削除する。

---

## エイリアス操作

エイリアスは同一エントリを複数のパスから参照する仕組み。
通常は `put()` で `link` 配列に `___rel: 'alternate'` を追加することで設定するが、`addalias` / `removealias` でも操作できる。

詳細は [framework.md](../framework.md#エイリアス横断検索) を参照。

### `addalias(feed)`

```typescript
addalias(feed: Entry[]): Promise<MessageResponse>
```

feed で指定したエントリにエイリアスパスを追加する。

---

### `removealias(feed)`

```typescript
removealias(feed: Entry[]): Promise<MessageResponse>
```

feed で指定したエントリからエイリアスパスを削除する。
