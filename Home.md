# コーディング規約

## GraphQL / Apollo Client

### 拡張子

GraphQLクエリの定義には.gql拡張子を使用します。  
.gqlファイルでクエリを記述することで、クエリの管理がより明確かつ集中的に行え、開発プロセスが効率化されます。

GraphQL ファイルでのクエリ定義（.gql）  
.gqlファイルでは、クエリを直接記述します。フラグメントの再利用やクエリの構造がより明確になり、開発者にとって理解しやすくなります。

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

このアプローチにより、GraphQLクエリが整理され、再利用しやすくなります。  
また、.gqlファイルはGraphQL Code Generatorのようなツールとの統合が容易であり、型安全性や開発効率が向上します。

### 命名規則

1. `.gql`ファイルの命名

`.gql`ファイルの命名には、`root_query`や`root_mutation`に合わせてlowerCamelCase（最初の単語は小文字で、以降の単語の最初の文字は大文字）を用います。

例：

- `me.gql`
- `artist.gql`
- `topCarousels.gql`

2. オペレーション名

GraphQLのオペレーション（クエリやミューテーション）の命名にはUpperCamelCase（各単語の最初の文字は大文字）を用い、プレフィックスには適切な動詞を付けます。

正しい例：

```gql
query GetMeEmail {
  me {
    id
    email
  }
}
```

誤った例：

```gql
query MeEmail {
  me {
    id
    email
  }
}
```

3. フラグメント名

GraphQLのフラグメント名にはUpperCamelCase（各単語の最初の文字は大文字）を使用し、プレフィックスとして「Core」を付けることで、そのフラグメントが共通または核となるフィールドセットを表すことを明示します。

フラグメント命名の例：

- `CoreUser`
- `CoreProductDetails`
- `CoreContactInfo`

この命名規則により、フラグメントがプロジェクト内のどこで使用されているか、またその目的が一目でわかりやすくなります。共通フラグメントの使用は、クエリの重複を減らし、メンテナンスを容易にするための重要な戦略です。

正しい例：

```gql
fragment CoreMeInfo on Me {
  id
  name
  email
}
```

このアプローチにより、フラグメントが明確に定義され、再利用しやすくなります。また、プロジェクト全体での一貫性と整理が促進され、開発プロセスの効率化が図られます。

### Query,Mutation定義粒度

共通して利用されるフィールドはフラグメント化し、個々の機能単位でクエリやミューテーションを定義することが重要です。これにより、データのオーバーフェッチ（必要以上のデータの取得）を防ぎ、効率的なデータ取得を実現します。

> [!WARNING]
> 機能を実装する際に、必要ないフィールドを取得しないように注意してください。これは、特にネットワーク帯域が限られている環境で重要です。

正しい例：

```gql
# 機能A,B共通利用フィールド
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
    ...CoreMeInfo
    email
  }
}
```

誤った例：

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
