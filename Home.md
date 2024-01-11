# コーディング規約

## GraphQL / Apollo Client

### 拡張子

中央集権的に管理することで意図しない箇所での定義を防ぎ、記述量が短いためgqlの拡張子を利用する 

<table>
<tr>
<td> .ts </td> <td> .gql </td>
</tr>
<tr>
<td>

```ts
import { gql } from '@apollo/client'

const CORE_ME_INFO_FIELDS = gql`
  fragment CoreMeInfo on Me {
    id
  }
`

const GET_ME_GENDER = gql`
  ${CORE_ME_INFO_FIELDS}
  query GetMeGender {
    me {
      ...CoreMeInfo
      gender
    }
  }
`

const GET_ME_EMAIL = gql`
  query GetMeEmail {
    me {
      ...CoreMeInfo
      email
    }
  }
`
```

</td>
<td>

```gql
fragment CoreMeInfo on Me {
  id
}

query GetMeGender {
  me {
    ...CoreMeInfo
    gender
  }
}

query GetMeEmail {
  me {
    ...CoreMeInfo
    email
  }
}
```

</td>
</tr>
</table>

### 命名規則

1. gqlファイル

命名はroot_query,root_mutationに合わせ、lowerCamelCaseで記載を行う
ex...`me.gql`
  `artist.gql`
  `topCarousels.gql`

2. operation名

UpperCamelCaseでプレフィックスに動詞を付け命名を行う
<table>
<tr>
<td> OK</td> <td> NG </td>
</tr>
<tr>
<td>

```gql
query GetMeEmail {
  me {
    id
    email
  }
}
```

</td>
<td>

```gql
query MeEmail {
  me {
    id
    email
  }
}
```

</td>
</tr>
</table>

3. Fragment名

UpperCamelCaseでプレフィックスにCoreを付け命名を行う

### Query,Mutation定義粒度

共通して利用するfiledはFragment化し、機能単位でQuery,Mutationを定義する

> [!WARNING]
> 機能を実装する際に、不要なfiledを取得しないようにするに注意してください。

<table>
<tr>
<td> OK </td> <td> NG </td>
</tr>
<tr>
<td>

```gql
# 機能A,B共通利用filed
fragment CoreMeInfo on Me {
  id
}

# 機能Aで利用
query GetMeGender {
  me {
    ...CoreMeInfo
    gender
  }
}

# 機能Bで利用
query GetMeEmail {
  me {
    email
  }
}
```

</td>
<td>

```gql
# 機能A,B共通利用filed
fragment CoreMeInfo on Me {
  id
}

# 機能A/Bで利用
# 機能Aでは、「gender」を利用していない場合オーバーフェッチになってしまう
query GetMeInfo {
  me {
    ...CoreMeInfo
    email
    gender
  }
}
```

</td>
</tr>
</table>

### Cache
Apollo Clientは GraphQLクエリ結果をメモリ内キャッシュ（グローバルな値）に保存する。これにより、同様のリクエストを送信することなく、すでにキャッシュされたデータのクエリにほぼ即座に応答できるようになる[機構](https://www.apollographql.com/docs/react/caching/overview/)を持っている

query

```gql
query GetEvent {
  event(idOrSlug: "1") {
    __typename
    id
  }
}
```

response

```json
{
  "data": {
    "event": {
      "__typename": "Event",
      "id": "9fec9820-3551-4665-8d97-1cf8f52b3e16"
    }
  }
}
```

- Cacheにdataが存在しない場合のリクエストフロー

```mermaid
sequenceDiagram
  Apollo Client->>InMemoryCache: GetEvent(idOrSlug: "1")
  Note over InMemoryCache: Event:9...6 でcacheがhitしない
  InMemoryCache->>GraphQL Server: サーバーリクエスト実行
  GraphQL Server->>InMemoryCache: サーバーからeventの結果返る
  Note over InMemoryCache: Event:9...6でcache作る
  InMemoryCache->>Apollo Client: Eventのcache返す
```

- Cacheにdataが存在する場合のリクエストフロー

```mermaid
sequenceDiagram
  Apollo Client->>InMemoryCache: GetBook(bookId: "5")
  Note over InMemoryCache: Event:9...6 でcacheがhit
  InMemoryCache->>Apollo Client: Eventのcache返す
  Note over GraphQL Server: (Server is never queried)
```


idと__typenameを利用しcacheの正規化を行い、サービス内回遊中（SPA遷移中）であれば、同様のリクエストを実行しないがあるため、schemaでidを取得することが可能なfiledの場合必ずidを取得すること。

- アンチパターン その1 id未指定

GetMeName→GetMeEmailの順でリクエストした場合、GetMeNameのcache dataが破棄され、再実行されることになる
```gql
# 機能Aで利用
query GetMeName {
  me {
    name
  }
}

# 機能Bで利用
query GetMeEmail {
  me {
    email
  }
}
```