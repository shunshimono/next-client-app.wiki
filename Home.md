# コーディング規約

## GraphQL / Apollo Client

### 拡張子について

**GraphQLクエリの定義には`.gql`拡張子を使用します。**  
`.gql`ファイルでクエリを記述することで、クエリの管理がより明確かつ集中的に行え、開発プロセスが効率化されます。

GraphQL ファイルでのクエリ定義（`.gql`）  
`.gql`ファイルでは、クエリを直接記述します。フラグメントの再利用やクエリの構造がより明確になり、開発者にとって理解しやすくなります。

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
また、`.gql`ファイルはGraphQL Code Generatorのようなツールとの統合が容易であり、型安全性や開発効率が向上します。

### 命名規則について

1. `.gql`ファイルの命名

- **`.gql`ファイルの命名には、`root_query`や`root_mutation`に合わせてlowerCamelCase（最初の単語は小文字で、以降の単語の最初の文字は大文字）を用います。**
- 例：`me.gql`,`artist.gql`,`topCarousels.gql`

2. オペレーション名

- **GraphQLのオペレーション（クエリやミューテーション）の命名にはUpperCamelCase（各単語の最初の文字は大文字）を用い、プレフィックスには適切な動詞を付けます。**

- 正しい例：`query GetMeEmail { ... }`
- 誤った例：`query MeEmail { ... }`

3. フラグメント名

- **GraphQLのフラグメント名にはUpperCamelCase（各単語の最初の文字は大文字）を使用し、プレフィックスとして「Core」を付けることで、そのフラグメントが共通または核となるフィールドセットを表すことを明示します。**
- フラグメント命名の例：`CoreUser`,`CoreProductDetails`,`CoreContactInfo`

### Query,Mutation定義粒度について

共通して利用されるフィールドはフラグメント化し、個々の機能単位でクエリやミューテーションを定義します。これにより、データのオーバーフェッチを防ぎ、効率的なデータ取得を実現します。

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

### Apollo Client Cacheに関する前提知識

Apollo Clientは、GraphQLクエリの結果をメモリ内キャッシュに保存します。これにより、同じリクエストを再度送信することなく、既にキャッシュされたデータに対してほぼ即座に応答することが可能となります。この機構は、アプリケーションのパフォーマンスを向上させ、不要なネットワークリクエストを削減します。

**クエリとレスポンス、キャッシュ構成例**

1. **クエリの送信**

最初に、Apollo Clientを介してGraphQLサーバーにクエリを送信します。この例では、IDが "1" のアーティストに関する情報を取得するクエリが実行されます。

クエリ例：

```gql
query GetArtist {
  artist(id: "1") {
    id
  }
}
```

2. **サーバーからのレスポンス**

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

3. **キャッシュへのデータ保存**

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

### キャッシュ用のフィールド指定する

- **全てのクエリでidとtypenameを指定する**
- これにより、キャッシュ内でのデータ管理が最適化され、キャッシュの効率が向上します。

```gql
query GetArtist {
  artist(id: "1") {
    id
    __typename # 当フィールドはGraphQL Code Generatorで自動付与する設定を加えるため定義不要です
    ...他のフィールド
  }
}
```

この規約に従うことで、Apollo Clientのキャッシュシステムの有効活用が促進され、アプリケーションの全体的なパフォーマンスが向上します。また、データの一貫性と整合性を保ちながら、効率的なデータ取得が可能になります。

### idがない場合のキャッシュマージのkeyFieldsとmerge設定する

Apollo Clientでは、オブジェクトのidが存在しない場合でも、keyFieldsとmergeオプションを利用してキャッシュを効果的に管理することが可能です。

`keyFields`の設定：
`keyFields`は、オブジェクトを一意に識別するためのフィールドセットを定義します。これにより、idフィールドがない場合でも、他のフィールド（またはフィールドの組み合わせ）を使用してオブジェクトを一意に識別することができます。

`merge`オプション：
`merge:true`オプションを使用すると、キャッシュ内で重複するデータが更新される際に、既存のデータと新しいデータが適切に統合されます。これにより、キャッシュ内のデータ整合性が保たれ、データの矛盾や重複を防ぐことができます。

キャッシュマージの例  
例えば、特定の条件に基づいて異なるクエリから同じタイプのオブジェクトが返される場合、keyFieldsとmerge:trueを設定することで、これらのオブジェクトを効果的にマージできます。

```ts
new InMemoryCache({
  typePolicies: {
    Artist: {
      keyFields: ['name', 'album'], // `id`フィールドがない場合の代替キー
      merge: true, // 重複するデータをマージ
    },
  },
})
```

キャッシュ内でのデータ格納：

```json
{
  "Artist:{\"name\":\"The Beatles\",\"album\":\"Abbey Road\"}": {
    "name": "The Beatles",
    "album": "Abbey Road",
    ...他のフィールド
  }
}
```

この例では、Apollo Clientは`name`と`album`の組み合わせを使用してArtistオブジェクトをキャッシュ内で一意に識別します。この方法により、idフィールドがない場合でもキャッシュを効果的に管理でき、データの整合性を保ちながら、異なるクエリから得られるデータを一貫して扱うことができます。

### useQuery/useLazyQuery/useMutationの利用方法と型定義について

GraphQLクエリの定義からCode Generatorを使用して生成された型定義とクエリを利用して、Apollo ClientのuseQuery/useLazyQuery/useMutationフックを使います。

型定義の適用例：  
以下の例では、GetArtistDocumentクエリに対応する型がdataに自動的に適用されています。これにより、data内のフィールド（この場合はartistやidなど）を使用する際に型安全性が保証されます。

```tsx
'use client'

import { useQuery } from '@apollo/client'

import { GetArtistDocument } from 'apollo/__generated__/client/graphql'

function Example() {
  const { data } = useQuery(GetArtistDocument)

  if (!data?.artist) return <div>...skeleton screen</div>

  return <div>{data.artist.id}</div>
}
```

このコードにおいて、data変数はGetArtistQuery（Code Generatorによって生成された型）に基づいて型付けされています。そのため、data.artistやdata.artist.idなどのフィールドを安全に利用でき、開発者は型不一致によるエラーについて心配する必要がありません。

### 子コンポーネントのdataを送った際の型定義方法について

親コンポーネントから子コンポーネントへデータを渡す際には、GraphQLクエリ定義から生成された型を利用します。これにより、コンポーネント間のデータの受け渡しにおいて型の整合性が保たれ、型関連のエラーを防ぐことができます。

型付けの例：
以下の例では、GetArtistDocumentクエリから得られたdataをChildコンポーネントに渡しています。GetArtistQuery型を用いて、Childコンポーネントのプロップスの型を定義しています。

```tsx
import {
  GetArtistDocument,
  GetArtistQuery,
  GetMeInfoDocument,
} from 'apollo/__generated__/client/graphql'

function Page() {
  const { data } = useQuery(GetArtistDocument)

  if (!data?.artist) return <div>...skeleton screen</div>

  return <Child data={data} />
}

type Props = {
  data: GetArtistQuery
}

function Child({ data }: Props) {
  return <div>{data.artist?.id}</div>
}
```

このコードでは、PageコンポーネントからChildコンポーネントへのデータの受け渡しに型GetArtistQueryが使用されています。これにより、Childコンポーネント内でdataを扱う際に、型安全性が確保されます。また、data.artistやdata.artist.idなどのフィールドにアクセスする際に、存在しないプロパティへのアクセスや型不一致によるエラーを防ぐことができます。

### Tips

#### Relay Style Paginationを利用した実装方法について

TODO

#### Next.js Apollo Clientの設定の仕方

TODO

#### React Server Componentsの使い方について

TODO

#### おすすめ拡張機能

TODO

### SEOを意識したコーディング手法について

TODO
