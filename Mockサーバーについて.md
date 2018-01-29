# Mockサーバーについて

`json-server` で実行するMockAPIについての解説

# エンドポイント

## GET /assets
ユーザーの持っているコインの種類名と保有枚数をオブジェクトの配列として返す

### サンプル
```
{
  "id": "ripple",
  "amount": 10.0011,
  "price_jpy": 129.46737
},
```

## POST /assets
ユーザーの持っているコイン種類・枚数をを新規登録

**Request**
```
{
  "id": "lisk",
  "amount": 0.5
}
```

**Response**
```
[リクエストのコピー]
```

## PUT /assets/[id]
ユーザーの持っているコインの枚数の更新

**Request**
```
{
  "id": "lisk",
  "amount": 0.2
}
```

**Response**
```
[リクエストのコピー]
```

## GET /articles
キャッチアップ画面に表示する投稿一覧のデータをオブジェクトの配列として返す

### サンプル
```
{
  "id": 1,
  "user_name": "がちゃたろう1",
  "url": "https://twitter.com",
  "comment": "その一",
  "good": 1,
  "bad": 3,
  "created_at": "2018/01/19 20:00"
}
```

## POST /articles
記事情報を新規投稿する

**Request**
```
{
  "id": 10,
  "url": "https://facebook.com",
  "comment": "その十",
  "good": 20,
  "bad": 3,
  "created_at": "2018/01/19 10:00"
}
```

**Response**
```
[リクエストのコピー]
```

## PUT /articles/[id]
記事情報を更新する

**Request**
```
{
  "id": 10,
  "url": "https://facebook.com",
  "comment": "その十ですぅ！！！",
  "good": 2000,
  "bad": 3,
  "created_at": "2018/01/19 10:00"
}
```

## POST /articles/[id]/good
記事に対して新規のgood

**Request**
```
{
  "uid": 10,
  "created_at": "2018/01/19 10:00"
}
```

**Response**
```
成功か否か
```

## PUT /articles/[id]/good
記事に対してgoodの変更

**Request**
```
{
  "uid": 10,
  "created_at": "2018/01/19 10:00"
}
```

**Response**
```
{
  "is_add": false //falseの場合はgoodが取り消されたと判断
}
```

## POST /articles/[id]/bad
記事に対して新規のbad

**Request**
```
{
  "uid": 10,
  "created_at": "2018/01/19 10:00"
}
```

**Response**
```
成功か否か
```

## PUT /articles/[id]/bad
記事に対してbadの変更

**Request**
```
{
  "uid": 10,
  "created_at": "2018/01/19 10:00"
}
```

**Response**
```
{
  "is_add": false //falseの場合はgoodが取り消されたと判断
}
```

## GET /coinIds
アセット情報登録画面の登録可能コイン選択肢用にコインIDとコインの名前をオブジェクトの配列として返す

### サンプル
```
{
  "id": "bitcoin",
  "name": "Bitcoin",
  "symbol": "BTC"
}
```

## GET /rates
id,jpyでの価格,以前の価格に比べての上下比などをオブジェクトの配列として返す。
アクセスのたびに用意されたものではなく、サーバー側で一括して外部APIを叩いてキャッシュとして保持しておいたもの。

### サンプル
```
{
  "id": "bitcoin",
  "name": "Bitcoin",
  "symbol": "BTC",
  "price_usd": "11719.7",
  "price_btc": "1.0",
  "percent_change_1h": "0.22",
  "percent_change_24h": "12.53",
  "percent_change_7d": "-14.58",
  "last_updated": "1516304665",
  "price_jpy": "1299558.46737",
  "24h_volume_jpy": "1943078148725.0769042969",
  "market_cap_jpy": "21846812417074"
}
```