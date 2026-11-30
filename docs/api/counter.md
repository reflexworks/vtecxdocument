# 採番・カウンタ

連番 ID の払い出しや、カウンタ値の操作を行うメソッド群。
vte.cx のカウンタ機能は、原子性が保証された連番採番に使用する。

---

## 連番採番

### `allocids(uri, num, targetService?)`

```typescript
allocids(uri: string, num: number, targetService?: string): Promise<string>
```

指定した URI のキーごとの連番から `num` 個の番号を払い出す。番号はキーごとに 1 から始まる。払い出した番号を**カンマ区切り**の文字列で返す（`num=1` なら 1 つ、`num=3` なら 3 つ）。

```typescript
const ids = await vtecxnext.allocids('/crm/customer/_ids', 1)
// 例: "42"（num=3 なら "42,43,44"）
const paddedId = ids.split(',')[0].padStart(10, '0')   // "0000000042"
```

- `num` は 1 以上、500 以下（システム設定）。
- そのキーに R・U・C のいずれかの権限が必要。

---

### `addids(uri, num, targetService?)`

```typescript
addids(uri: string, num: number, targetService?: string): Promise<number | null>
```

カウンタに `num` を加算し、加算後の値を返す。`num` にマイナスを指定すると減算する。`rangeids` で範囲を設定している場合は、範囲を超えると先頭に戻る（設定によってはエラー）。

```typescript
const next = await vtecxnext.addids('/counter/order', 1)
```

> カウンタの加算は、エントリの登録・更新とは別に確定する。在庫数などをエントリの更新と必ずそろえたい場合は、エントリの数値項目を `put` の `?_increment` で加算する（data.md の「数値項目の加算」）。

---

## カウンタ参照・設定

### `getids(uri, targetService?)`

```typescript
getids(uri: string, targetService?: string): Promise<number | null>
```

カウンタの現在値を取得する。

```typescript
const current = await vtecxnext.getids('/counter/order')
```

---

### `setids(uri, num, targetService?)`

```typescript
setids(uri: string, num: number, targetService?: string): Promise<number | null>
```

カウンタの値を指定した値に設定する。設定後の値を返す。

```typescript
await vtecxnext.setids('/counter/order', 1000)
```

---

## 範囲採番

### `rangeids(uri, range)`

```typescript
rangeids(uri: string, range: string): Promise<string>
```

`addids` で加算するカウンタに、値の範囲を設定する。`range` は `"{開始}-{終了}"` 形式。

- 範囲を設定すると、加算した値が `{終了}` を超えたときに `{開始}` に戻る。
- 末尾に `!` を付けて `"{開始}-{終了}!"` とすると、先頭に戻らずエラー（`Increment is out of range.`）になる。
- 空文字を指定すると範囲の設定を解除する。
- 戻り値は vte.cx のメッセージ（`Addids range has been set.`）。

```typescript
await vtecxnext.rangeids('/counter/order', '1000-1999')
```

---

### `getRangeids(uri)`

```typescript
getRangeids(uri: string): Promise<string|undefined>
```

`rangeids()` で設定した範囲（`"{開始}-{終了}"`）を返す。設定がない場合は `undefined`。
