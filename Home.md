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

### Apollo Client Cache

Apollo Clientは、GraphQLクエリの結果をメモリ内キャッシュに保存します。これにより、同じリクエストを再度送信することなく、既にキャッシュされたデータに対してほぼ即座に応答することが可能となります。この機構は、アプリケーションのパフォーマンスを向上させ、不要なネットワークリクエストを削減します。

クエリとレスポンス、キャッシュ構成例

1. クエリの送信

最初に、Apollo Clientを介してGraphQLサーバーにクエリを送信します。この例では、IDが "1" のアーティストに関する情報を取得するクエリが実行されます。

クエリ例：

```gql
query GetArtist {
  artist(id: "1") {
    id
  }
}
```

2. サーバーからのレスポンス

サーバーはクエリに応じてデータを処理し、レスポンスとしてクライアントに返します。このレスポンスには、要求されたデータ（この場合はアーティストのID）と、データの型が含まれます。

レスポンス例：

```json
{
  "data": {
    "artist": {
      "__typename": "Artist",
      "id": "40c7073c-4a9c-c9e7-514d-e4b827964071"
    }
  }
}
```

3. キャッシュへのデータ保存

Apollo Clientはレスポンスを受け取ると、自動的にそのデータを内部キャッシュに保存します。このプロセスでは、各オブジェクトに対して\_\_typename と id の組み合わせでキャッシュキーが生成されます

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
