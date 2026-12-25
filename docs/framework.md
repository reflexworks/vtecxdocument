# vte.cx フレームワーク仕様

vte.cx BaaS のデータモデル・アクセス制御・スキーマ設計に関するリファレンスです。
このドキュメントは vte.cx を使用するすべてのプロジェクトで横展開できます。

---

## データ構造

### URI 設計

`getFeed` は指定したパス以下の**エントリ一覧を返す**ため、1つのディレクトリに複数種類のデータを混在させてはならない。

#### NG パターン（データ混在）

```
/crm/customer/0000000001
/crm/customer/contact/...   ← 担当者が顧客と同じディレクトリ
/crm/customer/deal/...      ← 商談が顧客と同じディレクトリ
```

`getFeed('/crm/customer')` を呼ぶと顧客一覧だけでなく担当者・商談も返ってくる。

#### OK パターン（種類ごとに独立したディレクトリ）

```
/crm/customer/0000000001
/crm/customer/0000000001/contact   ← 顧客Aの担当者専用
/crm/customer/0000000001/deal      ← 顧客Aの商談専用
/crm/customer/0000000001/activity  ← 顧客Aの対応履歴専用
```

| クエリ                                  | 返るデータ           |
| --------------------------------------- | -------------------- |
| `getFeed('/crm/customer')`              | 顧客一覧             |
| `getEntry('/crm/customer/{id}')`        | 顧客データ（1件）    |
| `getFeed('/crm/customer/{id}/contact')` | その顧客の担当者のみ |
| `getFeed('/crm/customer/{id}/deal')`    | その顧客の商談のみ   |

#### 設計ルール

1. **1ディレクトリ = 1エンティティ種別** — 異なるエンティティを同じディレクトリ配下に置かない
2. **親子関係はパス階層で表現** — 子エンティティのパスに親IDを含める（例: `/crm/contact/{customerId}/{cid}`）
3. **folderacls はエンティティ種別ごとに登録** — データを置くルートパスをすべて登録する

---

### 戻り値の型

SDK メソッドごとに戻り値の型が異なる。`feed.entry` は SDK 内部で解決されるため、呼び出し側は意識しなくてよい。

| メソッド   | 正常時の型         | 204（データなし）    |
| ---------- | ------------------ | -------------------- |
| `getFeed`  | `VtecxApp.Entry[]` | `null` |
| `getEntry` | `VtecxApp.Entry`   | `null` |

エラー時は値が返らず、`VtecxNextError`（`status` と `message` を持つ）がスローされる。

```typescript
const entries = await vtecxnext.getFeed("/crm/customer")
// entries は VtecxApp.Entry[]（配列）。Array.isArray による正規化は不要

const entry = await vtecxnext.getEntry("/crm/customer/0000000001")
// entry は VtecxApp.Entry（単一オブジェクト）または null（204）
```

---

### entry.id の形式

`entry.id` は `{パス},{リビジョン}` の形式で返る。パスを取り出す場合は `,` より前の部分のみ使う。

```typescript
// NG: リビジョン番号が混入する
const id = entry.id.replace("/crm/customer/", "") // → "0000000001,3"

// OK: パス部分のみ取り出す
const id = entry.id.split(",")[0].replace("/crm/customer/", "") // → "0000000001"
```

---

## データ取得

### 使い分け

| 状況                                    | 使うメソッド                    |
| --------------------------------------- | ------------------------------- |
| 件数が少なく全件取得で問題ない一覧      | `getFeed(uri)`                  |
| 件数が多くページング必要な一覧          | `getPageWithPagination(uri, n)` |
| 一覧の中から1件を取得（詳細・編集画面） | `getEntry(uri)`                 |

**基本ルール:**

- 一覧データの取得はページングを前提に行う（`getPageWithPagination`）
- 一覧からデータを1件選んで取得する場合は、必ずデータキー（URI）を使って `getEntry` で取得する
- ページング不要な少量データ（マスタ・サブリストなど）は `getFeed` でよい

```typescript
// ページング一覧（顧客一覧など）
const entries = await vtecxnext.getPageWithPagination("/crm/customer?l=25", n)

// ページング不要一覧（件数が少ないサブリストなど）
const feed = await vtecxnext.getFeed("/crm/contact/0000000001")

// 1件取得（一覧→詳細遷移時、編集画面など）
const entry = await vtecxnext.getEntry("/crm/customer/0000000001")
```

---

### メソッド一覧

| メソッド                        | 用途                                                      |
| ------------------------------- | --------------------------------------------------------- |
| `getFeed(uri)`                  | ページング不要な一覧取得                                  |
| `getEntry(uri)`                 | データキーを指定して1件取得                               |
| `getPageWithPagination(uri, n)` | ページング一覧取得（`pagination` + `getPage` を一括処理） |
| `pagination(uri, pagerange)`    | カーソルリスト（pageindex）を作成                         |
| `getPage(uri, n)`               | 指定ページのデータを取得（カーソルリストが必要）          |

---

### ページング

vte.cx のページングは **カーソルリスト（pageindex）** を事前に作成してから、ページ単位でデータを取得する2ステップ方式を取る。

```
① pagination()  ─ 取得キー（URI）とページ範囲を指定してカーソルリストを作成
② getPage()     ─ 作成済みカーソルを使って指定ページのデータを取得
```

`getPageWithPagination(uri, n)` はこの2ステップを内部で自動処理する。n=1 のとき自動的に `pagination()` を呼び出す。データが存在しない場合は `undefined` を返す。

#### URI パラメータ

| パラメータ              | 指定箇所                  | 説明                          |
| ----------------------- | ------------------------- | ----------------------------- |
| `l=件数`                | URI クエリ                | 1ページ当たりの表示件数       |
| `n=ページ番号`          | `getPage()` が自動付加    | 取得するページ番号（1始まり） |
| `_pagination=start,end` | `pagination()` が自動付加 | カーソルを作成するページ範囲  |

> `pagination()` と `getPage()` に渡す URI は完全一致である必要がある（検索条件も含めて同一にすること）。

#### pagerange

`pagination(uri, pagerange)` の `pagerange` は `"開始ページ,終了ページ"` 形式。`getPageWithPagination` は 7 ページずつカーソルを作る（続きは裏で作り足す）。自分で `pagination()` を呼ぶ場合は、必要な範囲だけ作る。

```
"1,50"   ← ページ1〜50 のカーソルを一括作成
"51,100" ← ページ51〜100 を追加作成（続きがある場合）
```

#### 実装例

```typescript
const n = parseInt(vtecxnext.getParameter("n") ?? "1", 10)
const uri = `/crm/customer?l=25`

const entries = await vtecxnext.getPageWithPagination(uri, n)
return vtecxnext.response(200, entries ?? null)
```

#### PaginationInfo

`pagination()` の戻り値。

```typescript
type PaginationInfo = {
  lastPageNumber: number // 作成済みカーソルの最終ページ番号（0 = データなし）
  countWithinRange: number // 指定ページ範囲内のエントリ数
  hasNext: boolean // true = 指定 endPage を超えるデータが存在する
  isMemorysort: boolean // メモリソートモードかどうか
}
```

| 値                     | 意味                         | 対処                                            |
| ---------------------- | ---------------------------- | ----------------------------------------------- |
| `lastPageNumber === 0` | データが1件もない            | null または空を返す                             |
| `hasNext === true`     | endPage 以降にもデータがある | 必要なら `pagination(uri, '51,100')` を追加実行 |

---

## アクセス制御

### 概念

vte.cx のアクセス制御は **フレームワークが担う**。ACL で表現できる範囲は、API ルートでアクセス制御を実装しない。

```
① クライアント（APIルート）がデータにアクセス権限を付与する
② フレームワークがそのアクセス権限を参照してアクセス制御を行う
③ アクセス権限がない場合はフレームワークが HTTP 403 を返す
```

**ACL で表現できる範囲では、API ルートでロールチェック・オーナーチェックを重ねて実装しない。** folderacls とエントリの contributor 設定で制御する。

#### ACL の判定方法と、表現できないこと

- 判定は、アクセスしたエントリ自身から親フォルダへさかのぼり、**最初に見つかった contributor** で行う（そのエントリに contributor があれば、親の ACL は見ない）。
- ACL の主体として書けるのは **ユーザー（UID）・グループ（`/_group/...`、`*` によるワイルドカード可）・ログインユーザー全員（`+`）・全員（`*`）** だけ。
- エントリの項目の値で分けたい場合（「同じ企業の中で、担当店舗（`store_code`）が一致するデータだけ」など）は、グループ名に項目の値を埋め込む**項目値 ACL**（次項）を使う。フォルダに 1 つ書けば、配下のエントリごとにそのエントリの値で判定されるので、店舗の数だけ contributor を並べる必要はない。
- 項目値 ACL でも表現できない条件（複数の項目の組み合わせ、値の範囲など）は、ACL で「API 経由のみ（`E`）」と企業単位までを守り、**それより細かい範囲は API ルートで認可する**。この場合、書き込み系・読み取り系の全ルートで認可を漏れなく実装する必要がある（漏れると、同じ企業の担当外のデータに届く）。

#### 項目値 ACL（`${項目名}`）

contributor のグループ指定に `${項目名}` を書くと、**対象のエントリのその項目の値**で置き換えたグループで判定する。

```
urn:vte.cx:acl:/_group/store_${deal.store_code}_manager,CRUD
urn:vte.cx:acl:/_group/store_${deal.store_code}_staff,R
```

`deal.store_code` が `S01` のエントリは、`/_group/store_S01_manager` の所属者が CRUD、`/_group/store_S01_staff` の所属者が R でアクセスできる。グループ（`store_S01_manager` など）は、店舗ごとに作って所属を登録しておく。

| 操作 | 判定に使う値 |
| --- | --- |
| エントリの取得・削除 | そのエントリの値 |
| フィード検索・件数 | まず、`${…}` を `*` にしたグループ（`/_group/store_*_staff`）のどれかに所属していれば検索できる。結果は、エントリごとにその値で判定して、権限のないエントリを除いたもの |
| 登録 | 登録するエントリの値 |
| 更新 | 更新前の値と、更新後の値の両方（更新後に項目がなければ更新前の値） |

- グループ指定（`/_group/...`）でだけ使える。UID などの指定に `${…}` を書くと認可されない。
- **値がない・値が 2 つ以上ある・値に `/` `,` `*` 空白 `$` `{` `}` を含む場合は認可されない**（403）。項目値 ACL を使う項目は、必ず値が入る項目にし、template で入力を制限する。
- 他の contributor（`/_group/$admin` など）は従来どおりで、どれか 1 つで認可されればよい。
- TypeScript のテンプレートリテラル（`` ` ``）で書くと `${…}` が JavaScript の式として展開されてしまう。通常の文字列（`'urn:vte.cx:acl:/_group/store_${deal.store_code}_staff,R'`）で書く。
- 書式や項目名は、contributor の保存時にはチェックされない。判定時に値が取れなければ拒否になる。
- フォルダに付けた場合、フィード検索ではエントリごとに上位の ACL を調べる処理が増える。
- 登録・更新後の値で拒否された場合のメッセージは `The item value is not permitted by ACL.`。

---

### folderacls.json

アプリが使用するデータパスは、事前に vte.cx サーバーに登録する必要がある。

```json
[
  {
    "contributor": [
      { "uri": "urn:vte.cx:acl:/_group/$admin,CURD" },
      { "uri": "urn:vte.cx:acl:+,CURDE" }
    ],
    "link": [{ "___rel": "self", "___href": "/your/path" }]
  }
]
```

#### 主体と権限

| 主体             | 表記             | 用途                                      |
| ---------------- | ---------------- | ----------------------------------------- |
| システム管理者   | `/_group/$admin` | サービス作成者。必ず `CURD` を付与する    |
| ログインユーザー | `+`              | 認証済みユーザー全員。通常 `CURDE` を付与 |
| 全員（匿名含む） | `*`              | 公開データ（`R` のみ推奨）                |
| 特定ユーザー     | `{UID}`          | そのユーザーだけ                          |
| カスタムグループ | `/_group/{name}` | 独自ロール（例: `/_group/sales`）         |

| 権限 | 意味                                 |
| ---- | ------------------------------------ |
| `C`  | 作成（POST）                         |
| `R`  | 読取（GET）                          |
| `U`  | 更新（PUT）                          |
| `D`  | 削除（DELETE）                       |
| `E`  | サーバー側（vtecxnext 経由）のリクエストでのみ有効。ブラウザーから vte.cx への直接のリクエストには効かない |
| `O`  | そのエントリ自身にだけ有効（配下には効かない） |
| `L`  | 配下のエントリにだけ有効（そのエントリ自身には効かない） |

- `/_group/$admin` には必ず `CURD` を付与する（`E` を付けると直接アクセスが制限される）
- ログインユーザー（`+`）には `CURDE` を付与し、API 経由のみに制限する
- 子パスを登録する場合、親パスも必ず登録する

#### システムディレクトリ

先頭が `_` のパス（`/_group`、`/_html` など）はシステムディレクトリで、サービス作成時にフレームワークが自動生成する。folderacls.json への定義は不要。

---

### contributor によるアクセス権限付与

エントリへのアクセス権限は `contributor` フィールドで設定する。フォーマットは folderacls.json と同一。

```
urn:vte.cx:acl:{グループキーまたはUID},{権限}
```

```typescript
const uid = await vtecxnext.uid()
const entry = {
  link: [{ ___rel: 'self', ___href: '/crm/customer/0000000001' }],
  customer: { ... },
  contributor: [
    { uri: 'urn:vte.cx:acl:/_group/$admin,CURD' },
    { uri: `urn:vte.cx:acl:${uid},CURD` },
    { uri: 'urn:vte.cx:acl:/_group/viewer,R' },
  ],
}
```

#### contributor は「作成時に確定させる」— 更新では送らない

- **contributor を書き換えられるのは、そのエントリの所有者（作成したユーザー）と `/_group/$admin` の所属者だけ**。それ以外のユーザーが contributor を含む put を送ると、**値が同じでも** `Property 'contributor' is not writeable.` で拒否される（ACL で `U` を持っていても同じ）。
- 更新時に **contributor を省略すれば、現在の contributor がそのまま残る**。元のアクセス権限は失われない。

| 操作 | contributor |
| --- | --- |
| 新規作成 | **付ける**（省略すると親フォルダの ACL に従う） |
| 既存エントリの更新 | **付けない**（付けると、作成者以外のユーザーでは必ず失敗する） |
| ACL を変更したい | 作成者か `$admin` のセッションで、contributor を含めて put する |

```typescript
// ✅ 更新: contributor は送らない（現在の ACL が残る）
const existing = await vtecxnext.getEntry(uri)
const entry = {
  link: [{ ___rel: 'self', ___href: uri }],
  id: existing?.id,
  myData: { ... },
}
await vtecxnext.put([entry])

// ❌ NG: existing.contributor を引き継ぐ（作成者以外が実行すると "is not writeable" で失敗する）
// contributor: existing?.contributor,
```

#### 他のユーザーが作った保護エントリに書くとき

保護エントリ（contributor にグループ ACL を持つ）に書くには、**書き込み時点でそのグループに所属済み**である必要がある。グループの所属は 1 リクエストの開始時に解決されるため、**他のユーザーが作った保護エントリを更新する場合は、同じ feed に所属を積んでも効かない**。所属の登録を先の `put` で確定させ、本体は次の `put` で書く（自分で保護フォルダごと作る場合は、「データ構築の実践的注意点」§2 のとおり同一 feed でよい）。

---

### 401・403 レスポンスへの対応

403 は、未ログイン（セッション切れを含む）でも、ログイン中の権限不足でも返る。**401・403 を受けただけでログイン画面へ移さない。** ログイン中でも、1 回の権限エラーで作業中の画面から追い出してしまう。`uid()` でログイン状態を確かめ、それも 401・403 のときだけ移す。

| 状態 | `uid()` など、ログインが前提のメソッド | 権限のないデータへのアクセス |
| --- | --- | --- |
| Cookie がない（未ログイン、ログアウト後、Cookie の期限切れ） | 403 | 403 |
| Cookie はあるが、セッションが無効 | 401 | 401 |
| ログイン中 | 成功 | 403 |

- セッションの有効時間はプロパティ `_session.minute`（既定 30 分）。ログイン中のリクエストのたびに、セッションと Cookie の期限が延びる。Cookie も同じ長さで消えるため、**セッション切れの多くは 401 ではなく 403 になる**。401 だけをセッション切れとして扱わない。
- 延びた期限は、API ルートが `vtecxnext.response()` で返したときにブラウザの Cookie へ反映される。自分で作った `Response` を返すと、その分は延びない。
- セッションの Cookie は、同じブラウザのタブで共有する。別のタブでログアウトすると、開いたままの画面も未ログインになる。

ログイン状態を確かめる API ルート:

```typescript
// app/api/session/route.ts
import { NextRequest } from "next/server"
import { VtecxNext, isVtecxNextError } from "@vtecx/vtecxnext"

export const GET = async (req: NextRequest): Promise<Response> => {
  const vtecxnext = new VtecxNext(req)
  const result = vtecxnext.checkXRequestedWith()
  if (result) return result
  try {
    await vtecxnext.uid()
    return vtecxnext.response(200, { feed: { title: "ok" } })
  } catch (e) {
    // 未ログインは 401・403。通信の失敗などは未ログインにしない
    const isLoggedOut = isVtecxNextError(e) && (e.status === 401 || e.status === 403)
    return vtecxnext.response(isLoggedOut ? 401 : 503, {
      feed: { title: isLoggedOut ? "Unauthorized." : "Failed to check the session." },
    })
  }
}
```

画面側:

```typescript
/** 401・403 を受けたときに呼ぶ。未ログインならログイン画面へ移して true を返す */
export const redirectIfLoggedOut = async (status: number): Promise<boolean> => {
  if (status !== 401 && status !== 403) return false
  const res = await fetch("/api/session", {
    headers: { "X-Requested-With": "XMLHttpRequest" },
  }).catch(() => null)
  if (res?.status !== 401) return false // ログイン中、または確認できない → 移さない
  window.location.replace("/login")
  return true
}
```

- `false` のときは、呼び出し元でエラーを表示する。定期的な取得など、利用者が操作していない通信の失敗は表示しなくてよい。
- API ルートで `uid().catch(() => null)` のように失敗をまとめて未ログインにしない。通信の一時的な失敗でも、ログイン画面へ移ってしまう。`isLoggedin()` も同じ（どんな失敗でも `false` を返す）。

---

## スキーマ（template.xml）

### 構文

エンティティのフィールドは `<content>` 内に DSL で定義する。

```
エンティティ名
 フィールド名(型){範囲}
 フィールド名(型)!
```

- 1スペースインデントで子フィールド（ネスト）
- `!` で必須フィールド
- `{…}` で値の範囲を指定する。数値は値の範囲、string は文字数の範囲

| 書き方 | 意味 |
| --- | --- |
| `{10}` | 10 以下 |
| `{1~100}` | 1 以上 100 以下 |
| `{0~}` | 0 以上 |
| `{~10}` | 10 以下（`{10}` と同じ） |

- 例: 在庫数を 0 以上にする → `stock_quantity(int){0~}`
- **以前は `{N~}` が「N 以下」として扱われていた**（2026-11 に修正）。古いテンプレートで `{N~}` を「N 以下」のつもりで書いている場合は、`{N}` か `{~N}` に直す。
- 範囲の検証は、更新時にはリクエストで送った値に対して行われる（`?_increment` では加算後の値。§8.2）。違反すると `Minimum number of '…' not met.` / `Maximum number of '…' exceeded.` で put 全体が失敗する
- **型を書かない項目に `{…}` を付けると、Map 型（子要素の集まり）として扱われる。** string の文字数を指定する場合は `name(string){3~255}` のように型を明示する

#### 型

| 型                 | 用途                   |
| ------------------ | ---------------------- |
| `string`           | 文字列                 |
| `int`              | 整数                   |
| `long`             | 大きな整数（金額など） |
| `date`             | 日時（`yyyy-MM-dd`、`yyyy-MM-ddTHH:mm:ss+09:00`、`yyyyMMddHHmmss` など）|
| `boolean`          | 真偽値                 |
| `float` / `double` | 小数                   |
| `desc`             | 降順ソート用。`{項目名}_desc(desc)` と書くと、その項目の降順で並ぶ |

- 型を省略した場合や、上記以外の型を書いた場合は `string` になる。`string` に入れられるのは 10MiB まで。

### スキーマ変更の制約

- **フィールドの削除は不可** — 一度定義したフィールドは恒久的に残る
- **追加フィールドは必ず末尾に追記する** — 途中に挿入するとスキーマが壊れる
- **`entry.title`, `entry.subtitle` は使用しない** — 全フィールドを専用スキーマで定義する
- **フィールド名は `snake_case`** — 小文字英字・数字・アンダースコアのみ（先頭は小文字英字）

```
// ❌ NG: 既存フィールドの途中に挿入
activity
 next_action(string){500}
 next_action_date(date)     ← 途中に挿入
 contact_uri(string){500}   ← 既存フィールド

// ✅ OK: 既存フィールドをすべて保持し、末尾に追記
activity
 next_action(string){500}
 contact_uri(string){500}   ← 既存フィールドはそのまま
 next_action_date(date)     ← 末尾に追加
```

### template.xml ファイル全体の構造

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<feed>
<entry>
<content>customer
 name(string){255}
 address(string){500}
 phone(string){20}
 status(string){20}
deal
 name(string){255}
 amount(long)
 probability(int){100}
 scheduled_date(date)
</content>
<link href="/_settings/template" rel="self"></link>
<rights>
customer.status:/crm/customer
customer.assigned_uid:/crm/customer
deal.stage:/crm/deal
name;/crm/customer|/crm/deal
password#
</rights>
</entry>
<entry>
  <link href="/_settings/template_property" rel="self"/>
</entry>
</feed>
```

---

### インデックス設定（`<rights>` タグ）

フィールドに検索インデックスを設定することで、そのフィールドを使った絞り込み・ソートが可能になる。

#### 構文

```
{フィールドパス}:{フォルダパスの正規表現}
```

| 構文                  | 種類                   | 用途                             |
| --------------------- | ---------------------- | -------------------------------- |
| `field:path`          | 通常インデックス       | 完全一致検索・ソート・範囲検索   |
| `field;path`          | 全文検索インデックス   | 部分一致検索（`like` 検索）      |
| `field1\|field2;path` | 複数フィールド全文検索 | 複数フィールドをまとめて全文検索 |
| `field::path`         | DISTKEY                | 区画を分ける項目（会社コードなど）。検索では一致条件で指定する（「データ構築の実践的注意点」§7） |
| `field1+field2[+field3]:path` | 複合インデックス | 2〜3 項目の値をつないだ 1 つのインデックス。「状態で絞って日付順」などの組み合わせ検索（「データ構築の実践的注意点」§7） |
| `field={主体}+{RW}`   | フィールド ACL         | 主体（UID・グループ・`/*`）ごとに読込（R）・書込（W）を指定。カンマで複数。例: `customer.secret=/_group/$admin+RW,/*+R`。インデックスと同時に書く場合は `field:path=…` |
| `field#`              | 暗号化                 | フィールド値をサーバー側で暗号化（インデックスとは併用できない） |

#### 注意事項

- **同一フィールドへの複数パス設定は `|` で1行にまとめる**（別々の行に分けると "Already specified" エラー）
- インデックス追加後は必ず `pnpm upload:template` でサーバーに反映する
- **⚠️ インデックス設定前に登録済みのデータにはインデックスが適用されない** — インデックスを追加・変更したら、`PUT /d/?_updateindex`（vtecxnext では `updateIndex()`）でインデックスを作り直す（「データ構築の実践的注意点」§7）。親キーが 1 つのパス（`^/crm/customer$` など）の定義は、作り直すまでそのインデックスを使わずメモリで照合する（遅く、照合件数の上限もある）。親キーが正規表現の定義は、作り直すまで既存のデータが**エラーにならず黙って検索結果から漏れる**
- フォルダパスは正規表現のため `/crm/customer` は `/crm/customer` で始まるすべてのパスにマッチする

---

### インデックスを使った検索クエリ

```
/path?f&entity.field-eq-value&l=25
```

`f` パラメータ必須。インデックスは、検索条件の中から**自動で 1 つ選ばれる**（条件の並び順は問わない）。選ばれなかった条件はメモリフィルタになる。インデックスが使われるのは、演算子が `-eq-` / `-lt-` / `-le-` / `-gt-` / `-ge-` / `-fm-` と昇順ソートのときだけ（詳細は「データ構築の実践的注意点」§7）。

| 演算子 | 意味                      |
| ------ | ------------------------- |
| `-eq-` | 等しい（完全一致）        |
| `-ne-` | 等しくない                |
| `-lt-` | より小さい                |
| `-le-` | 以下                      |
| `-gt-` | より大きい                |
| `-ge-` | 以上                      |
| `-fm-` | 前方一致（LIKE 'value%'） |
| `-bm-` | 後方一致（LIKE '%value'） |
| `-rg-` | 正規表現                  |
| `-ft-` | 全文検索                  |

OR 条件: `?f&|field-eq-a&|field-eq-b`

### 全文検索における複数項目の検索条件についての注意事項

全文検索で複数項目が対象の場合、左辺において、|を使って複数の項目を記述してください。

注意：検索条件と全文検索Indexの左辺は完全一致である必要があります。つまり、以下のリクエストは、subInfo.favorite.food|subInfo.favorite.music-ft-XXXのように指定してください。(項目の順序も一致させてください)

```
subInfo.favorite.food|subInfo.favorite.music;/master|/data
```

---

## ユーザーと UID

### UID の発行

ユーザーがサービスに登録（サインアップ）すると、vte.cx フレームワークが自動的に **UID** を発行する。同時にユーザー専用ディレクトリ `/_user/{uid}` が生成される（folderacls.json への定義は不要）。

### UID の取得

```typescript
const vtecxnext = new VtecxNext(req)
const uid = await vtecxnext.uid()
```

### ログイン中のユーザー情報の取得

ログイン中ユーザーの詳細情報は `/_user/{uid}` エントリから取得する。

```typescript
const uid = await vtecxnext.uid()
const userEntry = await vtecxnext.getEntry(`/_user/${uid}`)
const email: string = userEntry?.contributor?.find((c) => c.email)?.email ?? ""
```

#### ユーザーエントリの構造（`/_user/{uid}`）

| フィールド             | 内容                                  |
| ---------------------- | ------------------------------------- |
| `title`                | アカウント                            |
| `subtitle`             | ニックネーム                          |
| `summary`              | ステータス（下表）                    |
| `contributor` の `email` | メールアドレス（入力したままの表記）  |

`vtecxnext.whoami()` でも同じエントリを取得できる。

- `contributor` には `email` 以外の要素（ソーシャルログインの `uri` など）も入ることがあるので、`email` を持つ要素を探して読む（先頭とは限らない）。
- メールアドレスは Passkey 登録時の確認コードの送信先になる。アカウントを変えずにメールアドレスを登録・変更するには `changeemail`（[api/user.md](api/user.md#メールアドレス登録変更)）を使う。

### アカウントの状態

| 状態   | summary 値  | ログイン                     |
| ------ | ----------- | ---------------------------- |
| 仮登録 | `Interim`   | 不可（確認メール未クリック） |
| 本登録 | `Activated` | 可                           |
| 無効   | `Revoked`   | 不可（`revokeuser` で無効化） |
| 退会   | `Cancelled` | 不可（`canceluser` で退会）   |

### サービス名の取得

```typescript
const serviceName = await vtecxnext.service()
```

### ユーザー専用データの保存

```typescript
const uid = await vtecxnext.uid()
const entry = {
  link: [{ ___rel: "self", ___href: `/crm/user/${uid}` }],
  user: { displayName: "John Doe", role: "sales" },
}
await vtecxnext.put([entry])
```

---

## パスワード変更

vtecxnext のパスワード変更には **2 つのフロー** がある。いずれも内部で `vtecxnext.changepass()` を呼び出し、vte.cx の `PUT /d/?_changephash` に送信する。

### SDK メソッド

```typescript
vtecxnext.changepass(newpswd: string, oldpswd?: string, passresetToken?: string, rxid?: string)
```

| 引数             | 説明                                                       |
| ---------------- | ---------------------------------------------------------- |
| `newpswd`        | 新しいパスワード（ハッシュ済み）                           |
| `oldpswd`        | 現在のパスワード（ハッシュ済み）。ログイン済みフローで使用 |
| `passresetToken` | パスワードリセットトークン。メールリセットフローで使用     |
| `rxid`           | 指定すると、その RXID で認証してから変更する（`loginWithRxid` の代わり） |

パスワードは送信前に `getHashpass(password)`（`@vtecx/vtecxauth`）でハッシュする。

### フロー 1：メールリセット（未ログイン）

```
/forgot-password でメールアドレスを入力
  → vtecxnext.passreset() でリセットメール送信
  → メール内リンク（_passreset_token & _RXID 付き URL）をクリック
  → /change-password ページで新パスワードを入力
  → POST /api/changepass?_RXID={rxid} に { newpswd, passresetToken } を送信
  → vtecxnext.loginWithRxid(rxid) でセッション確立後
  → vtecxnext.changepass(newpswd, undefined, passresetToken) を実行
```

### フロー 2：現在のパスワードで変更（ログイン済み）

```
/account/change-password を開く
  → 現在のパスワード・新しいパスワードを入力
  → POST /api/changepass に { newpswd, oldpswd } を送信（_RXID なし）
  → セッションクッキーで認証済みのまま
  → vtecxnext.changepass(newpswd, oldpswd) を実行
```

### API ルートの振り分けロジック

```typescript
const rxid = vtecxnext.getParameter("_RXID") ?? ""
if (rxid) {
  await vtecxnext.loginWithRxid(rxid)
} else if (!data.oldpswd) {
  return vtecxnext.response(401, { feed: { title: "Authentication error." } })
}
await vtecxnext.changepass(data.newpswd, data.oldpswd, data.passresetToken)
```

---

## グループ管理

### グループディレクトリの事前登録

グループ（`/_group/admin` など）は folderacls.json に定義し、`pnpm upload:folderacls` でサーバーに登録する。

```json
{
  "contributor": [
    { "uri": "urn:vte.cx:acl:/_group/$admin,CURD" },
    { "uri": "urn:vte.cx:acl:+,CURDE" }
  ],
  "link": [{ "___rel": "self", "___href": "/_group/admin" }]
}
```

### メソッド一覧

| メソッド                         | 用途                                           |
| -------------------------------- | ---------------------------------------------- |
| `addGroup(group)`                | 自分をグループに登録（グループのフォルダは作られない。事前に必要） |
| `joinGroup(group)`               | 管理者に招待されたグループへの参加確認         |
| `addGroupByAdmin(uids, group)`   | 管理者が指定ユーザーをグループに追加           |
| `leaveGroup(group)`              | グループから脱退                               |
| `leaveGroupByAdmin(uids, group)` | 管理者がユーザーをグループから削除             |
| `isGroupMember(uri)`             | ログインユーザーのグループ所属確認             |
| `getGroups()`                    | ログインユーザーが所属するグループの一覧取得   |

```typescript
await vtecxnext.addGroup("/_group/sales")
await vtecxnext.joinGroup("/_group/sales")
await vtecxnext.addGroupByAdmin([uid], "/_group/sales")
const isAdmin = await vtecxnext.isGroupMember("/_group/admin")
const groups = await vtecxnext.getGroups()
```

---

## エイリアス（横断検索）

エイリアスは、同じエントリに対して複数のパスから参照する仕組み。`link` 配列に `rel="alternate"` を追加することで設定する。

**エイリアスの主な用途は「逆引き」の実現である。** 例えば「あるユーザーが担当する顧客一覧」を取得したいとき、顧客側にインデックスを設けなくてもエイリアスパスで `getFeed` すれば顧客エントリが直接返る。

```
一次パス（正引き）:  /crm/customer/{cid}/member/{uid}  ← getFeed('/crm/customer/{cid}/member')
エイリアス（逆引き): /crm/member/{uid}/{cid}           ← getFeed('/crm/member/{uid}')
```

### 登録

エイリアスは別エントリを作るのではなく、**既存エントリの `link` 配列に `rel="alternate"` を追加**する。親パスの登録とエントリ更新を同一 `put()` にまとめる（親パスを先頭に配置すること）。

```typescript
const customer = await vtecxnext.getEntry(`/crm/customer/${cid}`)
const existingLinks = (customer as any)?.link ?? []
// 親パスは、まだ無いときだけ作る（他のユーザーが作った親に contributor を送ると失敗するため）
const parent = await vtecxnext.getEntry(`/crm/member/${uid}`)

await vtecxnext.put({
  feed: {
    entry: [
      ...(parent
        ? []
        : [{ link: [{ ___rel: "self", ___href: `/crm/member/${uid}` }], contributor }]), // 親パス（先頭）
      {
        // 更新なので contributor は送らない。link は rel ごとに置き換わるので既存の link も含める
        link: [
          ...existingLinks,
          { ___rel: "alternate", ___href: `/crm/member/${uid}/${cid}` },
        ],
        id: (customer as any)?.id,
      },
    ],
  },
})
```

### 逆引き検索

```typescript
const feed = await vtecxnext.getFeed(`/crm/member/${uid}`)
// feed は VtecxApp.Entry[]（顧客エントリが直接返る。別途 getEntry 不要）
```

### 担当者一覧の取得

```typescript
const customer = await vtecxnext.getEntry(`/crm/customer/${cid}`)
const memberUids = ((customer as any)?.link ?? [])
  .filter(
    (l: any) =>
      l.___rel === "alternate" && l.___href?.startsWith("/crm/member/"),
  )
  .map((l: any) => (l.___href as string).split("/")[3])
```

### 削除

**エイリアスのキーを指定して削除すると、エントリ本体は消えず、エイリアスだけが外れる。** エントリを読み直したり contributor を気にしたりする必要がないので、この方法を使う。

```typescript
// /crm/customer/{cid} は残り、エイリアス /crm/member/{uid}/{cid} だけが外れる
await vtecxnext.deleteEntry(`/crm/member/${uid}/${cid}`)
```

- `put` で link から alternate を除いて送る方法は使わない。link は rel ごとに「送れば置き換え・送らなければ現在のまま」なので、**最後の 1 つのエイリアスを外そうとして alternate を含まない link を送っても、エイリアスは外れない**。
- 本体のキー（`/crm/customer/{cid}`）を指定して削除すると、エントリ自体が削除される。

### エイリアスパスの権限設定

エイリアスパスも `folderacls.json` に登録する。

```json
{
  "contributor": [
    { "uri": "urn:vte.cx:acl:/_group/$admin,CURD" },
    { "uri": "urn:vte.cx:acl:+,CURDE" }
  ],
  "link": [{ "___rel": "self", "___href": "/crm/member" }]
}
```

---

## データ登録・更新

> **可能な限り `put()` の `feed.entry` にまとめて、API 呼び出しを1回にすること。**  
> これは vte.cx を使った実装における最重要の設計・実装方針である。

| 観点           | 個別 PUT（複数回）                         | まとめた PUT（1回）  |
| -------------- | ------------------------------------------ | -------------------- |
| パフォーマンス | N回のネットワーク往復                      | 1回のみ              |
| 原子性         | 途中でエラーが起きると中途半端な状態になる | 全件成功 or 全件失敗 |
| サーバー負荷   | リクエスト数が多い                         | 少ない               |

```typescript
// ✅ 複数エントリを1回の put() にまとめる
await vtecxnext.put([
  { link: [{ ___rel: 'self', ___href: '/crm/customer/001' }], customer: {...}, contributor },
  { link: [{ ___rel: 'self', ___href: '/crm/customer/002' }], customer: {...}, contributor },
])
```

### ⚠️ 親子データは必ず親を先に配置する

親パスが存在しない状態で子エントリを登録しようとすると `Parent path is required` エラーになる。

```typescript
// ✅ 正しい順序: 親 → 子パス
await vtecxnext.put([
  { link: [{ ___rel: 'self', ___href: '/crm/customer/001' }], customer: {...}, contributor },
  { link: [{ ___rel: 'self', ___href: '/crm/customer/001/contact' }], contributor },
  { link: [{ ___rel: 'self', ___href: '/crm/customer/001/activity' }], contributor },
])
// ❌ 誤った順序: 子パスを先に置くと Parent path is required エラー
```

---

## メール設定（properties.xml）

`setup/_settings/properties.xml` を編集して `pnpm upload:properties` を実行することで、ユーザー登録メールとパスワードリセットメールが有効になる。

### `/_settings/properties` — サーバー設定

```xml
<entry>
  <link href="/_settings/properties" rel="self"/>
  <rights>
_recaptcha.sitekey=your-recaptcha-site-key
_mail.user=apikey
_mail.password=SG.your-sendgrid-api-key
_mail.from=no-reply@your-domain.com
_mail.from.personal=Your Service Name
_mail.transport.protocol=smtp
_mail.smtp.host=smtp.sendgrid.net
_mail.smtp.port=587
_mail.smtp.auth=true
  </rights>
</entry>
```

| キー                  | 説明                                         |
| --------------------- | -------------------------------------------- |
| `_recaptcha.sitekey`  | reCAPTCHA Enterprise（スコア型）のサイトキー。チェックボックス型は `_recaptcha.sitekey.v2`。Enterprise を使う場合は `_recaptcha.projectid` と、サービスアカウントの設定（下記）も必要。どちらのサイトキーもない場合は従来の reCAPTCHA（`_recaptcha.secretkey`） |
| `_recaptcha.projectid` | reCAPTCHA Enterprise のサイトキーを作成した Google Cloud プロジェクトの ID |
| `_recaptcha.serviceaccount` | reCAPTCHA Enterprise に接続するサービスアカウントのメールアドレス（権限借用。推奨） |
| `_mail.user`          | SMTPユーザー名（SendGrid は固定値 `apikey`）。省略時は `_mail.from` |
| `_mail.password`      | SMTPパスワード（SendGrid APIキー）           |
| `_mail.from`          | 送信元メールアドレス                         |
| `_mail.from.personal` | 送信者表示名                                 |
| `_mail.smtp.host`     | SMTPホスト（SendGrid: `smtp.sendgrid.net`）  |
| `_mail.smtp.port`     | SMTPポート（`587`）                          |
| `_mail.transport.protocol` | `smtp` または `smtps`。ポート 587（STARTTLS）を使う場合は `smtp`。`smtps` にすると `_mail.smtp.port` は使われず、SSL の 465 番に接続する |
| `_mail.smtp.auth`     | SMTP 認証を行うか（省略時 `true`）           |
| `_mail.smtp.starttls.enable` | STARTTLS を行うか（省略時 `true`）     |

reCAPTCHA Enterprise に接続するサービスアカウントの認証方法は次の 2 つ。どちらでも使えるが、両方を設定した場合は `_recaptcha.serviceaccount` が優先される。

- **権限借用（推奨）**: `_recaptcha.serviceaccount` と `_recaptcha.projectid` を設定する。どちらも必須。あらかじめ、そのサービスアカウントに対する `roles/iam.serviceAccountTokenCreator` を `group:vtecx-group@vte.cx` に付与しておく（手順は [仕様](https://vte.cx/spec.html) の「reCAPTCHA Enterpriseの接続設定」）。
- **秘密鍵 JSON（非推奨）**: サービスアカウントの秘密鍵を `/_settings/recaptcha.json` に登録する。

### `/_settings/adduser` — ユーザー登録確認メール

```xml
<entry>
  <link href="/_settings/adduser" rel="self"/>
  <title>ユーザ登録のお申込み確認</title>
  <subtitle>text</subtitle>
  <summary>本登録URLをクリックしてください。

${VTECXNEXT_URL}/signup-completion?_RXID=${RXID}

トップページ ${URL}</summary>
  <content type="text/html"><![CDATA[<html>
<body>
<p>本登録URLをクリックしてください。</p>
<p><a href="${VTECXNEXT_URL}/signup-completion?_RXID=${RXID}">本登録はこちら</a></p>
<p>トップページ: <a href="${URL}">${URL}</a></p>
</body>
</html>]]></content>
</entry>
```

### `/_settings/passreset` — パスワードリセットメール

```xml
<entry>
  <link href="/_settings/passreset" rel="self"/>
  <title>パスワード変更</title>
  <subtitle>text</subtitle>
  <summary>以下のURLをクリックしてパスワード変更を行ってください。

${VTECXNEXT_URL}/change-password?${PASSRESET_TOKEN}</summary>
  <content type="text/html"><![CDATA[<html>
<body>
<p>以下のURLをクリックしてパスワード変更を行ってください。</p>
<p><a href="${VTECXNEXT_URL}/change-password?${PASSRESET_TOKEN}">パスワード変更はこちら</a></p>
</body>
</html>]]></content>
</entry>
```

| 変数                 | 内容                                                             |
| -------------------- | ---------------------------------------------------------------- |
| `${VTECXNEXT_URL}`   | アプリのベースURL（`.env.local` の `NEXT_PUBLIC_VTECXNEXT_URL`）。**vte.cx サーバーは置き換えない**。プロジェクトのアップロード処理で置き換えてから登録する |
| `${URL}`             | サービスの URL（vte.cx が置き換える）                             |
| `${RXID}`            | 本登録トークン（vte.cx が置き換える）                             |
| `${PASSRESET_TOKEN}` | `_passreset_token={トークン}&_RXID={RXID}` の文字列（vte.cx が置き換える） |
| `${PASSWORD}`        | `adduserByAdmin` でパスワードを自動生成した場合のパスワード        |

### その他のメール設定

| エントリ | 用途 | 詳細 |
| --- | --- | --- |
| `/_settings/changeaccount` | アカウント変更の確認コードメール | [api/user.md](api/user.md#アカウント変更) |
| `/_settings/changeemail` | メールアドレス登録・変更の確認コードメール | [api/user.md](api/user.md#メール設定) |
| `/_settings/changeemail_notice` | メールアドレス変更時に、変更前のメールアドレスへ送る通知（設定がなければ送らない） | [api/user.md](api/user.md#メール設定) |
| `/_settings/passkeyverify` | Passkey 登録の確認コードメール | [api/passkey.md](api/passkey.md#確認コードメール_settingspasskeyverify) |

---

## 匿名の書き込みの制限（回数・reCAPTCHA）

ACL の `*` で書き込みを許可したフォルダ（`*,CUE` など）には、未ログインの大量投入を止める制限を付けられる。`/_settings/properties` に設定する。設定がなければ制限しない。

```
_ratelimit.anonymous.write=20/60
_ratelimit.anonymous.write.total=1000/60
_captcha.required.anonymous=^/shop/[^/]+/order$
_captcha.required.anonymous.action=anonymous_write
```

| キー | 説明 |
| --- | --- |
| `_ratelimit.anonymous.write` | 利用者の IP アドレスごとの上限。`{回数}/{秒}` で指定する（例は 60 秒に 20 回） |
| `_ratelimit.anonymous.write.total` | フォルダ全体の上限。IP アドレスを変えた投入に備える |
| `_captcha.required.anonymous` | reCAPTCHA を必須にするフォルダの正規表現。書き込むキーか、その上位の階層のどれかに一致すると必須になる |
| `_captcha.required.anonymous.action` | reCAPTCHA のアクション名（省略時 `anonymous_write`）。画面で `grecaptcha.enterprise.execute` に渡す `action` と同じにする |

- 対象は未ログインでの登録・更新（エントリ、コンテンツ、登録用の署名付き URL の発行）。ログインしていれば制限しない。採番・加算・キャッシュの操作も対象外。
- 回数は **ACL を設定したフォルダごとに、リクエスト単位**で数える。1 回の `put()` に何件入れても 1 回。
- 上限を超えると 429 になり、何も書き込まれない。vtecxnext は `RateLimitError` をスローする（[util.md](api/util.md#isratelimiterrore)）。
- reCAPTCHA のトークンがないか検証に失敗すると 400 になる。トークンは `put` などの引数 `reCaptchaToken` で渡す。**アプリ側で先に `verifyRecaptcha` を呼ばないこと**（トークンは 1 回しか検証できない）。
- reCAPTCHA の必須化には `_recaptcha.sitekey` の設定が必要。設定がないと、対象フォルダへの未ログインの書き込みが 426 になる。
- 対応するのはスコア型の reCAPTCHA。チェックボックス型（`_recaptcha.sitekey.v2`）には対応していない。
- `_ratelimit.anonymous.write` は、利用者の IP アドレスを送る版の vtecxnext が必要。古い版からの書き込みには、フォルダ全体の上限だけが適用される。
- フォルダ全体の上限に達すると、正規の利用者も書き込めなくなる。通常の最大量より十分に大きくし、reCAPTCHA と併用すること。
- 設定の書式が誤っていると、未ログインの書き込みが 426 になる。

---

## 管理画面

管理画面 URL: https://admin.vte.cx/index.html

> **各サービスの管理画面へのアクセス手順:** https://admin.vte.cx にログイン → サービス一覧から該当サービスの「管理画面」ボタンを押下 → そのサービスの管理画面（エンドポイント管理・ユーザー管理など）が開く。

### エンドポイント管理

`folderacls.json` に相当するディレクトリパスとアクセス権限を管理する。`pnpm upload:folderacls` でアップロードした後、管理画面でも確認・追加編集が可能。

### スキーマ管理

`template.xml` のアップロードで作成されたスキーマを管理画面から確認できる。インデックス・フィールド ACL・暗号化の設定は `template.xml` の `<rights>` タグに記述する。

### データ確認

登録したデータはエンドポイント管理から参照できる。

1. https://admin.vte.cx/index.html にログイン
2. サービス一覧から対象サービスの「管理画面」を押下
3. 左メニューの「エンドポイント管理」をクリック

---

## データ構築の実践的注意点（同梱ドキュメント補足）

**実運用で踏みやすい落とし穴**をまとめる。

### 1. 親子関係のあるデータは「1トランザクション（単一feed・順序付き）」で登録する（最重要）

`post` / `put` / `postBDBQ` / `putBDBQ` は**キー（エンティティ種別）が異なるエントリも 1 つの feed にまとめて送れる**。フレームワークは feed を**上から順に**登録するので、親 → 子の順に並べれば 1 リクエストで親子を正しく構築できる。

```
1リクエストにまとめる（上から順に登録される）:
  /test
  /test/0001
  /_group/test_group
  /_group/test_group/111
```

**絶対禁止 — 親子があるのに親と子を別リクエストで非同期・並列に投げる。** 子が親より先に走るケースがあり、`Parent path is required`や `Access denied.` が発生する。

```
NG（A と B を並列）:
  A(同期): /test, /test/0001, /_group/test_group
  B(A と並列): /_group/test_group/111   ← A 前に走ると Access denied / 親無し
```

- `api/data.md` の `put(feed, isbulk?, parallel?, async?)` の **`parallel` / `async` フラグは「独立した兄弟データ」専用**。親子・依存関係があるエントリに対して使ってはいけない。
- 例: 顧客とその担当チームを一度に作る場合、グループ定義（`/_group/sales`）→ メンバー所属（`/_group/sales/{uid}`）→ 顧客本体（`/crm/customer/{cid}`）→ 配下フォルダ（`/crm/customer/{cid}/contact`）を**1 つの `put` feed**にまとめる。

> **親が登録済みと担保できる場合のみ**、大量の独立した子（例: `/test/0001`〜`/test/9999`）を非同期並列で投げて高速化してよい。

### 2. ACL 保護フォルダへの書き込みは「グループ所属を先に」同一feedへ

保護フォルダ（`contributor` にグループ ACL を持つ）配下にエントリを書くには、**書き込み時点でそのグループに所属済み**である必要がある。グループ定義 → メンバー所属 → 保護フォルダ → 保護フォルダ配下エントリ を**この順で同一feed**に積む。

- 例: `/crm/customer/{cid}/member` をグループ `/_group/sales` で保護している場合、所属付与（`/_group/sales/{uid}`）を配下エントリより**前**に同一 feed へ置く。
- 失敗例: 所属付与（実体なしエントリ）と保護フォルダ配下エントリ（実体ありエントリ）を**別リクエストで並列実行**すると、所属が確定する前に配下への書き込みが走り `Access denied. uri = /crm/customer/{cid}/member/{uid}` になる。→ 1 トランザクションに統一すれば解消する。

### 3. `putBDBQ` / `postBDBQ` を「実体なしエントリを含む親子feed」に使わない

- `putBDBQ` / `postBDBQ` は **BDB を 1 トランザクションで確定させた後、BQ（BigQuery）へ非同期で書き込む**。BDB と BQ は 1 つのトランザクションではない（§3.4）。また**エンティティ実体を持たないエントリ（フォルダ作成・グループ定義・メンバー所属・ACL/エイリアスのみ）は BQ に書けない**（`A value is required for the entry field.` エラー）。
- このため BDB+BQ を併用する目的で feed を「実体あり(BDB+BQ) / 実体なし(BDBのみ)」に分割して並列実行する実装をすると、**§1・§2 の親子順序が壊れる**。フォルダ/グループ/保護フォルダ配下を同時に作る初期構築には使わない。
- **使い分け**:
  - 初期構築・親子・グループ/ACL を含む一括登録 → **`put`（単一順序トランザクション・BDBのみ）**。
  - 親が担保済みで BQ 読みモデルを併用する通常業務データ（一覧・集計の対象）→ `putBDBQ`。

### 3.1 重複を防ぐ — まず「単一トランザクション（原子性）」、分割時のみ補償

vte.cx の 1 リクエストの **BDB への書き込み**（`put`、および `putBDBQ` の BDB 部分）は**原子的**。途中で失敗すれば**その feed は1件も登録されない**（BQ への反映は BDB の確定後に別途行われる。§3.4）。**`addids` で採番する実体（=再実行で新採番＝重複の温床）は、必ず 1 回の `put`（または `putBDBQ`）にまとめる。** こうすれば「失敗 → 何も残らない → 再実行で重複しない」が成立する。**分割（逐次 await の複数リクエスト）は重複・孤児の元**なので避ける。

**分割を減らす実装の要点:**

- **不要なフォルダ作成を feed に混ぜない**（フォルダは実体なし＝`putBDBQ` に入れると BQ エラー → 分割の原因になる）。
  - **静的なフォルダはサービス初期構築時に作成済み** → 都度の登録 API で作り直さない。
  - **動的に増えるフォルダは事前に作らず、書き込み側が upsert で自己修復**（下記）。
  - → 結果、本体エントリを **1 回の `putBDBQ`** だけで登録でき、原子的になる（途中失敗で 0 件）。
- **BDB のみで足りる子（BQ 不要なサブエンティティ）は、その親フォルダごと 1 回の `put`** にまとめる（順序付き・原子的）。

**それでも「BQ実体の親（`putBDBQ`）」と「BDB実体の子（`put`）」のように 1 トランザクションにできない場合**は、途中失敗で不整合が残る前提で次を満たす（前方回復）:

1. **残った不整合があってもアプリが正常動作する**＝**子の書き込み側が親フォルダを upsert で自己修復**する。例: 子エントリの POST 時、本体を書く前に `put([親フォルダのエントリ])` で親パスを担保しておく。
2. **再リクエストが冪等で成功する**＝同一 self パスへの `put` は upsert、key 指定の `putBDBQ` も upsert。ただし **`addids` 採番の実体は再実行で新採番＝重複** するため、分割が避けられない一括取り込みで重複を防ぐには**業務コードでの存在チェック**か**取り込みバッチ ID での冪等化**を設計する。
3. **ロールバック（補償削除）は delete 自体が失敗し得る**ため、**前方回復（自己修復＋冪等再実行）を第一選択**にする。

### 3.2 一括取り込み（数千〜数万件）が破綻しない設計

大量インポートで**やってはいけない**のは「1件ごとにサーバーと往復」すること（行ごとの `addids`／行ごとの存在チェック／巨大 feed の1リクエスト）。次の3点で件数に対して線形・低往復にする:

1. **採番はまとめて予約する。** `addids(uri, 1)` を行数分ループすると**1万回の往復で破綻**する。必要数を先に数えて **`addids(uri, N)` を1回**呼び、返値（最終ID）から**ローカルで連番採番**する（`await` 不要）。採番に飛び（gap）が出ても問題ない（§6）。
2. **存在チェックは一括 1（〜数）クエリにする。** 行ごとの存在確認は禁止。**CSV の業務コードだけを `IN` 句**でまとめて照会し（件数が多ければ 1000 件ずつチャンク）、`Map<業務コード, key>` を作って**メモリで突合**する。コストは**既存データ全体の規模ではなく取込件数**に比例する（全件取得 `getFeed(uri + '?l=*')` は既存が多いと破綻するので避ける）。
3. **書き込みはチャンクに分ける。** 1万件を1 feed で送ると payload 超過・タイムアウトになる。**500件程度ずつ**に分割して逐次 `await` する。各チャンクは原子的なので、途中失敗時も登録済み分は **業務コードでスキップ（冪等）** すれば再取り込みが安全。

> **冪等化（既存データのスキップ）はスケール対策と一体。** チャンク書き込みは全体としては原子的でないため、「既存の業務コードはスキップ」して**部分失敗後の再インポートで重複を作らない**ようにする。これにより「①一括予約採番 → ②一括存在チェック → ③チャンク書き込み（＋スキップ）」で 1万件でも線形・再実行安全になる。
>
> **自己参照する階層（ツリー）データも一括予約できる。** 「親 id を子に渡す」ため逐次に見えるが、①CSV 全体から**新規ノード数を数えて `addids(uri, N)` を1回**で予約 → ②ローカル採番で「名前 → id」を確定しつつ、親参照（`parent_id`）は**確定済みの親 id をマップから引く**（id 確定済みなので順序非依存）。ツリーを**フラットパス**（`/crm/category/{id}`・親子関係は `parent_id` フィールドで表現）で持てば**書き込みもチャンク可**になり、ノードが大量でも線形・低往復で取り込める。

### 3.3 BQ テーブルは「初回書き込み」で作成される — 読取の Not found を許容する

BigQuery のテーブルは**そのエンティティを初めて `putBDBQ`/`postBQ` した時に作成**される。よって**まだ1件も書いていないエンティティを `execBQ` で読む**と `Not found: Table ... was not found in location ...` で失敗する。

- **読取（存在チェック・一覧）ではこの例外を握りつぶし、「0件」として処理を続行**する。最初の書き込み後はテーブルができる。例: 一括取り込みの存在チェッククエリは `Not found: Table`（`/not found/i` かつ `/table/i`）を検知したら空の結果を返し、全件を新規として登録する。
- 書き込み（`putBDBQ`）はテーブルを自動作成するので握りつぶさない（本当のエラーを隠さない）。
- 同様に、初回データが無いエンティティに対して BQ 読みの一覧を叩く経路も、空表示にフォールバックできるようにする。

### 3.4 BDB と BQ の同時更新（BDBQ）の保証範囲

**BDB が正。BQ は後から反映される写し（結果整合）。** API の成功は「BDB に確定した」ことを意味し、「BQ に反映された」ことは意味しない。

| 段階 | 同期／非同期 | 内容 |
| --- | --- | --- |
| 1. BDB 更新 | 同期 | 通常の `put` と同じ。feed 内のエントリは全部か無かで確定する。配送待ちの記録 `/_bdbq/{UUID}` も同じトランザクションで作る |
| 2. BQ 書き込み | 非同期 | サーバ内の非同期タスクが BQ に行を追加する。成功すると記録を消す |
| 3. 再送 | 非同期（定期） | 2 の失敗やサーバの異常終了で記録が残った場合、定期チェック（バッチジョブサーバの `?_check`。5 分ごと）が作成から 5 分を過ぎた記録を読み、**その時点の BDB の内容**を BQ に送り直す |

- `putBDBQ` / `postBDBQ` / `deleteBDBQ` の `async` 指定は、**段階 1 も非同期にするか**を決める。`async=false` でも段階 2 は非同期。

#### BQ テーブルの持ち方と読み方（必須）

BQ のテーブルは**追記専用**。更新・削除のたびに行を追加し、既存の行は書き換えない。

| 列 | 内容 |
| --- | --- |
| `key` | エントリのキー（URI） |
| `id` | エントリの id（`{キー},{リビジョン}`） |
| `updated` | `putBDBQ` / `postBDBQ` / `deleteBDBQ` の場合は **BDB の更新日時**（削除の行は削除日時）。ミリ秒まで一致し、マイクロ秒の 3 桁は書き込み時に付く。`postBQ` / `deleteBQ` の場合は BQ に書き込んだ時刻 |
| `deleted` | 削除を表す行なら `true` |

現在の内容は、**`key` ごとに `updated` が最大の行**を取り、`deleted = false` で絞って読む。`deleted = false` だけで絞ると古い行も返る。

```sql
SELECT f.*
FROM `project.dataset.customer` AS f
INNER JOIN (
  SELECT key, MAX(updated) AS updated
  FROM `project.dataset.customer`
  WHERE key LIKE '/crm/customer/%'
  GROUP BY key
) AS k
ON f.key = k.key AND f.updated = k.updated
WHERE f.deleted = false
```

- 再送などで**同じ内容の行が複数入ることがある**。書き込み時の重複排除はなく、上の読み方で「最新の 1 行」を選ぶことで吸収する。

#### 現状の制約（アプリ側で考慮すること）

1. **書き込んだ直後は BQ で読めないことがある。** 書き込み直後の表示や、更新結果の確認は BDB（`getEntry` / `getFeed`）で読む。BQ は「少し遅れてもよい一覧・集計」に使う。
2. **BQ への反映が 10 分程度遅れることがある。** BQ への書き込みに失敗した場合や、サーバが異常終了した場合は、定期チェックの再送で反映される。テンプレートに項目を追加した直後の書き込みは、BQ 側の列の反映が間に合わず、これに当たることがある。`async=true` で BDB の更新前にサーバが異常終了した場合は、BDB にも BQ にも入らない。
3. **同じキーを短時間に続けて更新すると、BQ に古い版が先に見えることがある。** 非同期で書き込むため、行が入る順番は更新順と入れ替わることがある。`updated` は BDB の更新日時なので、すべての行が入れば、上の読み方で最後に更新した内容が選ばれる。同じキーに `putBDBQ` と `postBQ` を混ぜて使うと `updated` の基準が異なるため、順番は保証されない。
4. **`deleteFolder` / `deleteEntry` は BQ に反映されない**（§5）。

### 4. グループ管理者・グループ参加系は「別 API」。同一feedに混ぜられない

`createGroupadmin`・`addGroupByAdmin` / `leaveGroupByAdmin` などは**通常のデータ feed とは別のエンドポイント**。1 つの `put` feed には同梱できない。→ 依存がある場合は **親（グループ）の登録を `await` で確定してから逐次呼ぶ**（並列にしない）。

- 例: グループ作成後に管理者を割り当てる `createGroupadmin([{ group: '/_group/sales', uids: [uid] }])` は、グループを作る `put` の確定後に逐次実行する。

### 5. 削除は BQ 残留に注意 — `deleteFolder` は BDB のみ

- `deleteFolder` / `deleteEntry` は **BDB のみ**削除する。BQ に複製のあるエンティティ（`putBDBQ` で書いたもの）は **`deleteBDBQ`** を使わないと **BQ レコードが残留**し、再登録時に幽霊行・カラム衝突の原因になる。
- 配下を列挙してまとめて消す場合も、BQ 複製を持つ種別は `deleteBDBQ` を通す。

### 6. 採番（`addids`）の実務

- `addids(uri, num)` は**原子的・単調増加**。`num` をまとめて予約できる（大量挿入は **N 件を一括予約**して採番往復を減らす）。
- **連番に飛び（gap）はあり得る**: 採番後に登録失敗・冪等スキップが起きると番号が欠ける。**連番が密であることに依存しない**。
- **業務コード ≠ BDB キー**: 採番した key を self パスのキーにする。`customer_code` 等の業務コードはデータフィールドで**一意保証が無い**（同一コードが並存し得る）。一覧の行 key・重複チェックは BDB パス（key）側で行う。

### 7. フィールドインデックスの実務的制約（インデックス設定の補足）

本文はインデックス種別（`field:path`=通常 / `field;path`=全文）を説明するが、運用上の以下が重要:

#### インデックスに使う条件は自動で選ばれる

- 1 回の検索で使うインデックスは 1 つだけ。**検索条件の中から自動で選ばれ、並び順は問わない。** 選ばれなかった条件は、取得したエントリをサーバ側メモリで 1 件ずつ照合する。
- 選ばれる順は次のとおり。同じ順位の単体インデックスが複数あれば、条件の並びが先のもの。
  1. 複合インデックス（条件がそろうもの。下記「複合インデックス」）
  2. 単体インデックスの一致（`-eq-`）
  3. 単体インデックスの前方一致（`-fm-`）
  4. 単体インデックスの範囲（`-lt-` / `-le-` / `-gt-` / `-ge-`）
- インデックスが使われるのは、演算子が `-eq-` / `-lt-` / `-le-` / `-gt-` / `-ge-` / `-fm-` と昇順ソートのときだけ。**`-ne-` / `-bm-` / `-rg-` だけの検索はメモリでの全件照合**になる。
- 昇順ソート（`s=項目`）がある場合は、ソート項目を含むインデックスの中から選ぶ。選べなければメモリでソートする。ソートは 1 つだけで、OR 条件とは併用できない（エラー）。**降順ソート（`-desc`）は常にメモリでのソート**。
- インデックスが効くのは、検索対象の親パスがインデックス定義のパス（正規表現）に合うときだけ。作り直し中（下記の building）のインデックスは使われない。
- OR 条件では、条件のグループごとに選ばれる。全文検索（`-ft-`）は対象外。
- どのインデックスが使われるかは `_checkindex` で確認できる（下記「DISTKEY」）。

#### メモリでの照合には上限がある（結果が欠けることがある）

- メモリで照合する件数には上限がある（既定 50,000 件）。上限に達すると、**要求した件数に足りないまま**、続きのカーソルを付けてステータス 206 で結果を返す（0 件のこともある）。
- `getFeed` はこのとき `FetchLimitExceededError` をスローする（`e.nextpage` に続きのカーソル、`e.entries` に取得できた分）。結果が黙って欠けることはない。続きを取りに行く場合は `getFeedResponse` を使い、`status === 206` を確認してカーソルで続きを取得する。
- XML や MessagePack で受け取ると `feed.rights="*"` の印が付くが、vtecxnext（JSON）では印は見えない。206 で判定する。

#### インデックスは既存データに遡及しない → `_updateindex` で作り直す

- 後から追加したインデックスは、登録済みのエントリには作られない。インデックスを追加・変更したら、`pnpm upload:template` の後に **`PUT /d/?_updateindex`**（vtecxnext では `updateIndex()`）でインデックスを作り直す。
- template の更新で追加・変更したインデックスは **building（作り直し中）** になり、検索に使われずメモリでの照合になる。`_updateindex` が終わると **ready** になり、インデックスが使われる。**作り直しは自動では始まらない**ので、`_updateindex` を実行するまで building のまま。
- building / ready で管理されるのは、親キーが 1 つのパスの定義（`^/crm/customer$` のように、正規表現の記号を含まないもの）だけ。親キーが正規表現の定義と DISTKEY・全文検索インデックスは管理されず、すぐ検索に使われるので、作り直すまで既存のデータは**エラーにならず、黙って検索結果から漏れる。**
- 状態はエントリ `/_settings/indexstatus` の category に、`scheme` = `{親キー}#{項目名}`、`label` = `building` / `ready` で記録される（サービス管理者のみ参照できる）。

```json
{
  "feed": {
    "entry": [
      { "link": [{ "___rel": "self", "___href": "/crm/customer" }], "title": "customer.status,customer.assigned_uid" }
    ]
  }
}
```

| 項目 | 内容 |
| --- | --- |
| `link rel="self"` | 作り直す対象の**親キー**。対象はその直下のエントリだけ（配下は再帰的にたどらない）。親キーが複数ある場合はエントリを並べて指定する |
| `title` | 対象の項目名（カンマ区切り）。空なら全インデックス項目（複合インデックスを含む）。複合インデックスは `deal.status+deal.deal_date` のように定義どおりに書く（構成項目だけを指定しても作り直されない） |
| `category` の `scheme` | DISTKEY の項目名（任意） |
| 実行できる人 | サービス管理者（`/_group/$admin`）のみ |
| 実行方式 | 非同期（202 Accepted）。バッチジョブサーバが、親キーの直下をカーソルで全件たどって作り直す |

- 親キーごとに指定する必要がある。`/company/{cc}/tenant/{mc}/...` のように親が分かれている場合は、対象の親キーをすべて並べる。
- 完了は、`/_settings/indexstatus` で対象が `ready` になったことで確認できる（building / ready で管理される定義のみ）。ready になった直後は、インデックスの反映が少し遅れることがある。途中で失敗した場合は building のまま。管理されない定義は完了を知る手段がなく、作り直しの途中の検索は一部だけを返す。
- `_deleteindex`（vtecxnext では `deleteIndex()`）で、同じ指定のインデックスを削除できる。

#### DISTKEY（区画を分ける項目）

- `<rights>` に `field::path` の形で書く（例: `deal.company_code::^/crm/deal$`）。
- DISTKEY を設定したフォルダでは、インデックスと全文検索インデックスが DISTKEY の値ごとに分けて作られる。検索条件に **DISTKEY の一致条件**とインデックス項目の条件を書くと、「会社コードで一致＋状態」「担当者で一致＋日付順」のような検索ができる。DISTKEY の条件の位置は問わない。例: `/crm/deal?f&deal.stage-eq-open&deal.company_code-eq-{cc}`
- **DISTKEY の一致条件がない検索では、インデックスは使われず、メモリでの照合になる**（エラーにはならない）。メモリでの照合には上限がある（上記）ので、大きなフォルダでは結果が欠けることがある。DISTKEY なしでも検索したい場合は、下記の `_distkey.plainindex` を設定する。
- **全文検索では DISTKEY の条件（一致 `-eq-`）が必須。** 位置は問わない。指定しないと `Distkey is required in the case of the key and full text search.` エラーになる。
- DISTKEY のフォルダでも、**値のない項目のインデックスは作られない**（DISTKEY のないフォルダと同じ）。その項目でのインデックス検索・ソートの結果に、値のないエントリは含まれない。
- 既存のフォルダに設定する場合は、`_updateindex` での作り直しと検索条件の見直しが必要。
- 検索でどのインデックスが使われるかは、`GET {キー}?f&{検索条件}&_checkindex` で確認できる（サービス管理者のみ）。例: `Index search: deal.status+deal.deal_date, Distkey: deal.company_code`

#### 複合インデックス（`項目1+項目2[+項目3]`）

2〜3 項目の値をつないだ 1 つのインデックス。「状態で絞って日付順」「店舗と状態で一致＋金額の範囲」のような組み合わせを、インデックスだけで検索・ソートできる。

```
deal.company_code::^/crm/deal$
deal.status+deal.deal_date:^/crm/deal$
deal.store_code+deal.status+deal.amount:^/crm/deal$
```

- DISTKEY のフォルダでは DISTKEY の区画内に、DISTKEY のないフォルダでは親キーの下に作られる。DISTKEY のフォルダでは、検索に DISTKEY の一致条件が必要。
- 構成項目は template に存在する項目。**配列・子要素を持つ項目・配列の配下の項目・暗号化項目は使えない。** フィールド ACL（`=…`）も付けられない。違反は template の更新時にエラーになる。
- インデックス数の上限には 1 つとして数える。
- **構成項目のどれかに値がないエントリには作られない。** 複合インデックスで検索した結果には、そのエントリは含まれない。複合インデックスは、必ず値が入る項目で組む。

検索で使われる条件（条件の並び順は問わない）:

| 検索条件（`deal.status+deal.deal_date` の場合） | 使われるか |
| --- | --- |
| `deal.status-eq-open&deal.deal_date-ge-2026-01-01` | 使われる（前の項目は一致、最後の項目は一致・前方一致（文字列のみ）・範囲・昇順ソート） |
| `deal.status-eq-open&s=deal.deal_date` | 使われる（状態で絞って日付順） |
| `deal.status-eq-open` | 使われない（最後の項目の条件がない。単体インデックスがあればそちらを使う） |
| `deal.deal_date-ge-2026-01-01` | 使われない（前の項目の一致条件がない） |
| `s=deal.status` | 使われない（先頭の項目のソートは単体インデックスで行う） |

- 3 項目の場合は、**途中の項目でのソート**もできる。`deal.store_code-eq-S01&s=deal.status` は、`deal.store_code+deal.status+deal.amount` を使い、状態、金額の順に並ぶ。ただし、後ろの項目（金額）に値がないエントリは含まれない。
- 最後の項目まで条件がそろう複合インデックスを、途中の項目のソートより優先する。それぞれの中では項目数の多いものが優先される。
- **降順ソート（`-desc`）には使われない**（メモリでのソート）。

#### DISTKEY のフォルダで DISTKEY なしの検索もする（`_distkey.plainindex`）

サービス設定（`properties.xml`。利用者が手動でアップロードする）に `_distkey.plainindex.{連番}={親キーの正規表現}` を書くと、一致する DISTKEY のフォルダでは、DISTKEY の区画内のインデックスに加えて、**DISTKEY なしの単体インデックス**も作られる。初期状態ではどのフォルダも対象外。

```
_distkey.plainindex.1=^/crm/deal$
```

- DISTKEY を指定しない検索（例: `?f&deal.status-eq-open`、`?f&s=deal.deal_date`）で、DISTKEY なしの単体インデックスが使われる。DISTKEY を指定した検索は区画内のインデックスを使う。
- 複合インデックスは対象外（DISTKEY の区画内にだけ作られる）。
- 設定より前に登録したエントリには作られない。設定後に `_updateindex` で作り直す（building / ready の管理対象外）。

| フォルダ | 単体インデックス | 複合インデックス |
| --- | --- | --- |
| DISTKEY なし | 親キーの下 | 親キーの下 |
| DISTKEY あり | DISTKEY の区画内 | DISTKEY の区画内 |
| DISTKEY あり＋`_distkey.plainindex` | 区画内と DISTKEY なしの両方 | DISTKEY の区画内のみ |

#### その他

- **正規表現検索（`-rg-`）はアンカーされる**ため部分一致は値の両端に `.*` が必須（`.*{値}.*`）。インデックスは効かない。
- 全文索引（`-ft-` / `field;path`）はサーバ負荷が高い。件数が少ない一覧の部分一致は `-rg-`、大量データの部分一致は全文索引か BQ 読みモデルで行う。

### 8. 楽観的排他制御（`id = {path},{revision}`）

- エントリの `id` は **`{自パス},{リビジョン}`**。更新時に `revision` を渡すと不一致で **409**（楽観ロック）。
- `revision` を省略した削除/更新は**強制**（上書き）。同時更新が起こり得る箇所は revision を必ず引き回す。
- **`revision` を省略しても 409 になることがある。** 更新中のキーには排他フラグが立つため、同じキーへの書き込みが同時に来ると、後から来た側は待たずに 409 になる。409 は「少し待って再実行」で回復できるようにする。
- 排他は書き込み処理の間だけ有効なフラグで、BDB のトランザクションとは別のもの。**「読んでから書く」処理は、`revision` を付けて 409 なら読み直す**形にする。`revision` なしで読み直さずに書くと、他の更新を上書きする。
- **数値の加算・減算（在庫数・残高など）は、読み直しの代わりに `?_increment` を使う**（§8.2）。

### 8.1 更新時のマージは「最上位の項目単位」

- 更新（put）では、現在のエントリに、**リクエストで値がある最上位の項目だけ**を上書きする。値のない（送らなかった）最上位の項目は現在の値が残る。
- **最上位の項目の中身は、項目ごとではなく丸ごと置き換わる。** 例えば現在 `customer: { name, address, phone }` のエントリに `customer: { phone }` だけを送ると、`name` と `address` は消える。

```typescript
// ❌ NG: customer.phone だけを送る → customer.name / address が消える
{ link: [...], customer: { phone: '03-...' } }

// ✅ OK: 現在の customer を取得し、変更した値を含めて丸ごと送る
const existing = await vtecxnext.getEntry(uri)
{ link: [...], id: existing.id, customer: { ...existing.customer, phone: '03-...' } }
```

- `link` は rel ごとに、送れば置き換え・送らなければ現在の値が残る。`contributor` は送らなければ現在の値が残る（「アクセス制御」の contributor の節）。

### 8.2 数値項目の加算は `?_increment`

put するエントリの `id` に `?_increment` を指定すると、そのエントリに書いた数値項目の値を**差分**として扱い、サーバーが排他中に読んだ現在値に足して更新する。同じ put の他のエントリと 1 トランザクションで確定するので、「在庫を減らす」と「出荷伝票を登録する」を 1 回の put で整合させられる。

```typescript
// 在庫を 3 減らし、出荷伝票を登録する（どちらかが失敗すれば両方とも反映されない）
await vtecxnext.put([
  {
    id: '?_increment',
    link: [{ ___rel: 'self', ___href: '/inventory/stock/S001' }],
    stock: { quantity: -3 },
  },
  {
    link: [{ ___rel: 'self', ___href: '/inventory/shipment/A100' }],
    shipment: { item_code: 'S001', quantity: 3 },
  },
])
```

- 加算できるのは `int` / `long` の項目だけ。マイナスで減算。
- 加算エントリには、加算する数値項目以外の値（`title`、文字列項目、`contributor` など）を書けない。`id`・`link` は可。配列の中の項目も不可。いずれも 400。
- `link rel="self"` のキーが必須。`#` による自動採番は不可。
- **差分で指定しなかった項目は現在の値のまま残る**（§8.1 の「最上位の項目単位で丸ごと置き換え」は起きない）。例: `stock: { quantity: -3 }` だけを送っても `stock.item_code` は消えない。
- エントリが無ければ現在値 0 として**登録**する。値が未設定の項目も 0 から加算する。
- `revision` は照合しない（排他中に読んだ最新値に足すので、加算が失われることはない）。ただし同じキーへの同時書き込みは §8 と同じく 409 になり得るので、**409 なら少し待って再実行**する。処理中に同じエントリが登録・削除された場合も 409。
- **template の範囲指定は加算後の値で検証される。** `stock(int){0~}` にしておけば、在庫がマイナスになる put は `Minimum number of '…' not met.` で全体が失敗する（引当不足の検出に使える）。
- 加算結果が `int` / `long` の範囲を超えると 400（`Overflow occurred in increment.`）。
- **put 専用。** post に含めると 400（`_increment can only be specified with PUT.`）。
- `addids`（採番カウンタ）はエントリの登録・更新とは別のトランザクションで確定する。**数量と伝票を必ずそろえたい場合は `addids` ではなく `?_increment` を使う。**

**1 回の put に複数の加算エントリを含める場合**

- **キーの異なる加算エントリは、いくつでも 1 トランザクションで確定する。** 全キーを排他してから現在値を読み、加算後の値をまとめて検証する。1 件でもエラー（在庫不足など）なら、どのエントリも反映されない。
- **同じキーのエントリを 2 つ以上含めると 400（`Keys are duplicated.`）で、何も反映されない。** 受注明細ごとに加算エントリを作ると、同じ商品が 2 行あるだけで失敗する。**送る前にキーごとに差分を合計し、1 エントリにまとめる。**
- **`isbulk: true` は使わない。** 一括更新はエントリを 1 件ずつ別に確定するので、加算と伝票の整合が崩れる。1 回の put の上限（1000 件）を超える場合は、整合が必要な単位で put を分ける。
- 409 のときは put 全体が反映されていない。`revision` を持たないので、同じ内容をそのまま再送してよい。

```typescript
// 明細から、在庫キーごとの差分を合計してから加算エントリを作る
const deltas = new Map<string, number>()
for (const line of order.lines) {
  const key = `/inventory/stock/${line.item_code}`
  deltas.set(key, (deltas.get(key) ?? 0) - line.quantity)
}
const feed = [...deltas].map(([key, delta]) => ({
  id: '?_increment',
  link: [{ ___rel: 'self', ___href: key }],
  stock: { quantity: delta },
}))
feed.push({ link: [{ ___rel: 'self', ___href: `/inventory/shipment/${order.id}` }], shipment: { status: 'allocated' } })
await vtecxnext.put(feed)
```

### 9. 一覧の全件列挙は `?l=*`（既定ページサイズの切り捨て回避）

- `getFeed` は**既定ページサイズで切り捨てられ得る**。ツリー構築のように全件が要る場合（例: カテゴリの親子組み立て）は **`?l=*`** を付けて全件取得する。付けないと親が欠けて子がルート化しツリーが壊れる。

### 10. 冪等性・self パスの再 PUT

- 同一 self パスへの `put` は **upsert（冪等）**。同所属・同フォルダ定義を再度含めても安全（初期構築の再実行に耐える）。
- ただし §1〜§3 の順序・トランザクション境界は崩さないこと。

---

### チェックリスト（初期構築・親子を含む登録を書くとき）

1. 親 → 子 → 孫の順に **1 つの feed** に並べたか（グループ定義 → 所属 → 保護フォルダ → 配下エントリ）。
2. 親子・依存があるのに **並列/別リクエスト**になっていないか（`parallel`/`async`、`Promise.all` 分割に注意）。
3. フォルダ/グループ/ACL のみの実体なしエントリを **BQ 経路（putBDBQ）に流していない**か（BDB の `put` を使う）。
4. **トランザクションを分けた場合、途中失敗の補償を設計したか**（子書き込み側で親を自己修復／再実行が冪等で成功／§3.1）。
5. `createGroupadmin` 等の別 API は **親確定後に逐次**呼んでいるか。
6. BQ 複製を持つ種別の削除は **`deleteBDBQ`** か。
7. 検索に使うインデックスを `_checkindex` で確認したか（DISTKEY のフォルダは DISTKEY の一致条件が必要）。インデックスを追加・変更したら **`_updateindex` で作り直した**か（§7）。
8. 更新で **contributor を送っていない**か（作成者以外では失敗する）。最上位の項目を**丸ごと**送っているか（§8.1）。
9. BQ を読む処理は **`key` ごとの最新行**を選んでいるか。書き込み直後の確認を BQ でしていないか（§3.4）。

---

## よくあるエラー

### Parent path is required.

```
VtecxNextError: Parent path is required. /your/path
```

**原因**: 登録しようとしたパスの親ディレクトリが vte.cx サーバーに存在しない。

**対処**: `folderacls.json` に不足している親パスを追加して `pnpm upload:folderacls` を実行する。

例: `/crm/user/${uid}` への登録が失敗する場合 → `/crm` と `/crm/user` の両方が必要。

---

### Key is required.

```
VtecxNextError: Key is required.
```

**原因**: `put()` で送信するエントリに `link` が指定されていない。

**対処**: エントリに `link` を明示する。

```typescript
const entry = {
  link: [{ ___rel: 'self', ___href: '/crm/user/uid123' }],
  user: { ... }
}
```

#### `id` フィールドについて

| フィールド                  | 用途                       | 形式                             | 必須       |
| --------------------------- | -------------------------- | -------------------------------- | ---------- |
| `link[___rel=self].___href` | リソースのパス（キー）指定 | `/path/to/entry`                 | PUT で必須 |
| `id`                        | 楽観的排他制御（競合判定） | `{path},{revision}` 例: `/foo,3` | 任意       |

- `id` を含めると、サーバーが現在のリビジョンと照合し、不一致の場合 **409 Conflict** を返す
- `id` を省略すると競合チェックなしで強制上書き

---

### 403 Forbidden

**原因**: アクセス権限がない。未ログイン（セッション切れを含む）のまま、ログインユーザーにしか権限のないデータにアクセスした場合も 403 になる。

**対処**:

- 未ログイン（セッション切れ）→ `uid()` で確かめてから、ログイン画面へ移す（「401・403 レスポンスへの対応」）
- `folderacls.json` のパスに権限が付与されていない → 権限設定を見直して `pnpm upload:folderacls` を再実行

**原因の見分け方**: vte.cx のログで、メッセージと `[subMessage]` を見る（`[subMessage]` はクライアントには返らない）。

| ログ | 原因 |
| --- | --- |
| `Access denied. uid = {UID}, uri = {キー}` | そのユーザーに、`uri` への ACL の権限がない。`uid` が空または `null` なら未ログイン |
| `Access denied.` ＋ `Authentication is required.` | 未ログインで、`uid()` などログインが前提のメソッドを呼んだ |
| `Access denied.` ＋ `APIKey is required.` / `APIKey is invalid.` | 環境変数 `VTECX_APIKEY` が未設定、または誤っている |

> localhost と `https://{サービス名}.vte.cx` はセッションが独立している。localhost で確認する場合は localhost でログインし直す必要がある。

---

### 401 Unauthorized

**原因**: 認証情報が間違っている（IDまたはパスワードの誤り）。または、送られたセッションが無効（期限切れなど）。セッションの Cookie がない場合は、401 ではなく 403 になる（「401・403 レスポンスへの対応」）。

`login()` は失敗しても例外をスローせず、戻り値の `status` に 401 を返す。

---

### 204 No Content

**意味**: エラーではなく、**対象データが存在しない**ことを示す正常レスポンス。

**対処**: エラーとして扱わず、「データなし」の状態として処理する。

```typescript
const entry = await vtecxnext.getEntry("/crm/customer/0000000001")
if (entry == null) {
  // データが存在しない（204）
}
```

---

### 409 Conflict

**原因**: 次のいずれか。

- `id`（リビジョン）が不一致（楽観的排他制御）
- 同じキーへの書き込みが同時に来た（`id` を省略していても起きる。§8）
- 同じ検索条件のページングのカーソルを作成中（`Pagination locked.` で始まるメッセージ。[api/data.md](api/data.md#カーソル作成中の待ち時間)）

**対処**: `getEntry` で最新取得し `id` を更新してから再 PUT する。同時書き込みの場合は、少し待って再実行する。ページングの場合はデータの競合ではないので、少し待ってそのまま再実行する。

---

### Already specified

**原因**: 同一フィールドを複数行でインデックス設定している。

**対処**: `field:/path1|/path2` で1行にまとめる。

---

### Property 'contributor' is not writeable.

**原因**: エントリの作成者・`/_group/$admin` の所属者以外のユーザーが、contributor を含む put を送った（値が同じでも拒否される）。

**対処**: 更新では contributor を送らない（省略すれば現在の ACL が残る）。ACL を変える必要がある場合は、作成者か `$admin` のセッションで実行する（「アクセス制御」の contributor の節）。

---

### Minimum number of '…' not met. / Maximum number of '…' exceeded.

**原因**: template.xml の `{最小~最大}` の範囲外の値を書き込もうとした。put 全体が失敗する。

**対処**: 値を見直す。`?_increment` の場合は加算後の値で検証される（在庫の引当不足など。§8.2）。古いテンプレートで `{N~}` を「N 以下」のつもりで書いている場合、現在は「N 以上」として扱われるので `{N}` か `{~N}` に直す（「スキーマ（template.xml）」の構文）。
