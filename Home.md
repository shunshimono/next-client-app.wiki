# コーディング規約

## GraphQL / Apollo Client

### 拡張子

tsファイルより記述量が少ないため、gqlの拡張子を利用する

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

cache構成

```json
{
  "ROOT_QUERY": {
    "__typename": "Query",
    "artist(id:'1')": "Artist:40c7073c-4a9c-c9e7-514d-e4b827964071"
  },
  "Artist:40c7073c-4a9c-c9e7-514d-e4b827964071": {
    "__typename": "Artist",
    "id": "40c7073c-4a9c-c9e7-514d-e4b827964071"
  }
}
```

query

```gql
query GetArtist {
  artist(id: "1") {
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

#### リクエストフロー

1. cacheが存在しない場合

```mermaid
sequenceDiagram
  Apollo Client->>InMemoryCache: artist(id: "1")
  Note over InMemoryCache: artist(id: "1") property not hit
  InMemoryCache->>GraphQL Server: サーバーリクエスト実行
  GraphQL Server->>InMemoryCache: サーバーから結果が返る
  Note over InMemoryCache: artist(id: "1"):Artist:4...1でcaching
  InMemoryCache->>Apollo Client: cache返す
```

2. cacheが存在する場合

```mermaid
sequenceDiagram
  Apollo Client->>InMemoryCache: artist(id: "1")
  Note over InMemoryCache: artist(id: "1") property hit
  InMemoryCache->>Apollo Client: artist(id: "1"):Artist:4...1のcache返す
  Note over GraphQL Server: (サーバーへのリクエストは行われない)
```

#### cacheへのアクセス方法

1. "\_\_typename:id"をkeyにして、参照先を作成していく
2.
