# サーバーセッション

サーバーサイドのセッション領域にデータを保存・取得・削除するメソッド群。
セッションデータはリクエストをまたいで保持される（ユーザーセッションに紐付く）。

- **セッションがない状態で呼ぶとエラー（400）になる。** ログイン後に使う。
- セッションが終わる（ログアウト・タイムアウト）と消える。セッションの有効時間はプロパティ `_session.minute`（既定 30 分）。
- 同じ名前で保存すると上書きする。

データ型に応じて 4 種類のサブタイプがある: `Feed`（エントリ一覧）、`Entry`（1 件）、`String`（文字列）、`Long`（整数）。

---

## Feed（エントリ一覧）

### `setSessionFeed(name, feed)`

```typescript
setSessionFeed(name: string, feed: Entry[]): Promise<boolean>
```

feed データをセッションに保存する。

```typescript
await vtecxnext.setSessionFeed('cart', [...entries])
```

---

### `getSessionFeed(name)`

```typescript
getSessionFeed(name: string): Promise<Entry[]|undefined>
```

セッションから feed データを取得する。

```typescript
const cart = await vtecxnext.getSessionFeed('cart')
```

---

### `deleteSessionFeed(name)`

```typescript
deleteSessionFeed(name: string): Promise<boolean>
```

セッションから feed データを削除する。

---

## Entry（1 件）

### `setSessionEntry(name, entry)`

```typescript
setSessionEntry(name: string, entry: Entry): Promise<boolean>
```

エントリ 1 件をセッションに保存する。

---

### `getSessionEntry(name)`

```typescript
getSessionEntry(name: string): Promise<Entry|undefined>
```

セッションからエントリ 1 件を取得する。

---

### `deleteSessionEntry(name)`

```typescript
deleteSessionEntry(name: string): Promise<boolean>
```

セッションからエントリを削除する。

---

## String（文字列）

### `setSessionString(name, str)`

```typescript
setSessionString(name: string, str: string): Promise<boolean>
```

文字列をセッションに保存する。

```typescript
await vtecxnext.setSessionString('selectedTab', 'overview')
```

---

### `getSessionString(name)`

```typescript
getSessionString(name: string): Promise<string | null>
```

セッションから文字列を取得する。

```typescript
const tab = await vtecxnext.getSessionString('selectedTab')
```

---

### `deleteSessionString(name)`

```typescript
deleteSessionString(name: string): Promise<boolean>
```

セッションから文字列を削除する。

---

## Long（整数）

### `setSessionLong(name, num)`

```typescript
setSessionLong(name: string, num: number): Promise<boolean>
```

整数値をセッションに保存する。

```typescript
await vtecxnext.setSessionLong('stepIndex', 2)
```

---

### `getSessionLong(name)`

```typescript
getSessionLong(name: string): Promise<number | null>
```

セッションから整数値を取得する。

---

### `deleteSessionLong(name)`

```typescript
deleteSessionLong(name: string): Promise<boolean>
```

セッションから整数値を削除する。

---

## カウンタ

### `incrementSession(name, num)`

```typescript
incrementSession(name: string, num: number): Promise<number | null>
```

セッション上の整数に `num` を加算し、加算後の値を返す。値がない場合は 0 から加算する。

```typescript
const count = await vtecxnext.incrementSession('viewCount', 1)
```
