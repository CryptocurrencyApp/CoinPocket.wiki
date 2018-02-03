# Mockサーバーについて

`json-server` で実行するMockAPIについての解説

# エンドポイント

## POST /users
ユーザを新規登録

**Request**
```
{
  "name": "hoge",
  "user_id": "xlkt1a2x204f",
  "password": "fkdsalhf@wgtoiht2okdsangat:lkdhg4t",
  "mail": "example@example.com",
  "sex": "man",
  "birthday": "1996/01/01"
}
```

## GET /users/:id
ユーザ情報の取得
**Response**
```
{
  "name": "hoge",
  "user_id": "xlkt1a2x204f",
  "password": "fkdsalhf@wgtoiht2okdsangat:lkdhg4t",
  "mail": "example@example.com",
  "sex": "man",
  "birthday": "1996/01/01",
  "created_at": "2018/01/01/00:00:00"
}
```

## PUT /users/:id
ユーザを編集

**Request**
```
{
  "name": "hoge",

  "password": "fkdsalhf@wgtoiht2okdsangat:lkdhg4t",
  "mail": "example@example.com",
  "sex": "man",
  "birthday": "1996/01/01"
}
```

## GET /users/:id/articles
ユーザ一人の投稿一覧

**Response**
```
[{
  "id": 1,
  "user_id": "3kba03hba93u9g",
  "user_name": "がちゃたろう1",
  "url": "https://twitter.com",
  "comment": "その一",
  "good": 1,
  "bad": 3,
  "created_at": "2018/01/19 20:00"
},...
]
```

## GET /users/:id/articles/:id
ユーザ1人の1投稿表示

**Response**
```
{
  "id": 1,
  "user_id": "3kba03hba93u9g",
  "user_name": "がちゃたろう1",
  "url": "https://twitter.com",
  "comment": "その一",
  "good": 1,
  "bad": 3
}
```

## PUT /users/:id/articles/:id
ユーザ一人の投稿編集

**Request**
```
{
  "id": 1,
  "user_id": "3kba03hba93u9g",
  "user_name": "がちゃたろう1",
  "url": "https://twitter.com",
  "comment": "その一",
  "good": 1,
  "bad": 3
}
```

## GET /assets
ユーザーの持っているコインの種類名と保有枚数をオブジェクトの配列として返す

### サンプル
```
{
  "id": "ripple",
  "amount": 10.0011,
  "price_jpy": 129.46737
}
```

## POST /assets
ユーザーの持っているコイン種類・枚数を新規登録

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
  "user_id": "xxx",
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
  "user_id": "xxx",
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
  "user_id": "xxx",
  "url": "https://facebook.com",
  "comment": "その十ですぅ！！！",
  "good": 2000,
  "bad": 3,
  "created_at": "2018/01/19 10:00"
}
```

## PUT /articles/[id]/good
記事に対してgoodの変更

**Request**
```
{
  "is_add": false
}
```

## PUT /articles/[id]/bad
記事に対してbadの変更

**Request**
```
{
  "is_add": false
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

## POST /login
ログインする

### サンプル

**request**
```
{
  "email": "example@example.com",
  "password": "<SHA-256 hashed password>"
} 
```

**response**
success 200
```
{
  "userId": "<user id>"
}
```

other error 4XX, 5XX
```
{
  "message": "<error message>"
}
```