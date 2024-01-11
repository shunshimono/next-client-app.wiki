# コーディング規約

## GraphQL / Apollo Client

### スキーマ定義ファイル拡張子について
#### 以下の理由からgqlの拡張子を利用する
- 記述量が短い
- スキーマ定義ファイルをgql拡張子を利用することで、意図しない箇所でのschema定義を防ぐことができる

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

`.ts`
```ts
// NG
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

`.gql`
```gql
// OK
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




### ファイル命名規則
- 今後バックエンド側がパフォーマンス的な観点でschema確認を行う可能性を含め、探しやすいように命名はroot_query,root_mutationに合わせる
- ex...`me.gql`
`artist.gql`
`topCarousels.gql`




#### お気持ち
tsファイルに記載すると、codegenの設定だったり、必要以上にファイルを増やさなくてもよく簡潔ではあるが、簡潔だからこそ「おやこんなところクエリが。。。」となる可能性があり、自分としては、.gqlファイルに定義し分離を行い中央集権的に管理したい←大規模向きだと考えてる。どのサービスもいずれ大規模目指すやろ！今のうちから最高の設計しておこうぜ！的な気持ちもある


### 各画面またはコンポーネントで利用するquery,mutation（以下queryで統一。※mutationの場合はその言葉に読み替えてください）の定義方法について

- me schemaを利用する場合は、me.tsにqueryを定義する
- プレフィックスに動詞を付ける
```gql
query GET_ME_INFO{
  me {
    birthDay
  }
}
```
- ユースケース⓵ コンポーネントA、コンポーネントBでもme queryを利用するが取得するfiledが違う場合はFragmentを利用する
共通filedをフラグメントで定義
```gql
export const CORE_ME_INFO_FIELDS = gql`
  fragment CoreMeInfo on Me {
    id
  }
`;

// コンポーネントAで利用
export const GET_ME_GENDER = gql`
  ${CORE_ME_INFO_FIELDS}
  query GetMeInfo {
    me {
      ...CORE_ME_INFO_FIELDS
      gender
    }
  }
`;

// コンポーネントBで利用
export const GET_ME_EMAIL = gql`
  ${CORE_ME_INFO_FIELDS}
  query GetMeInfo {
    me {
      ...CORE_ME_INFO_FIELDS
      email
    }
  }
`;
```

- ユースケース② コンポーネントAで利用するクエリのfiled取得少ない番をコンポーネントB利用したい場合でも、クエリの使い回しはしない（多い場合でも一緒）。コンポーネントAで利用で利用したクエリが先に実行された場合、apollo clientのcacheにdataが溜まり、コンポーネントBで利用で利用するはずだった、GET_ME_EMAILが実行されずに勝手にコンポーネントAで利用したクエリの結果を使ってくれる。コンポーネントBが初回にレンダリングされたとき、コンポーネントAのクエリを利用すると、想定外の負荷がかかるので以下の方法を選択すること
```gql
export const CORE_ME_INFO_FIELDS = gql`
  fragment CoreMeInfo on Me {
    id
  }
`;

// コンポーネントAで利用
export const GET_ME_INFO = gql`
  ${CORE_ME_INFO_FIELDS}
  query GetMeInfo {
    me {
      ...CORE_ME_INFO_FIELDS
      name
      iconImage
      email
      phoneNumber
      realFamilyName
      realFirstName
      realFamilyNameKana
      realFirstNameKana
      birthYear
      birthMonth
      birthDay
      prefecture
      gender
      walletAddress
      creditCards
      isEmailVerified
      language
      createdAt
      updatedAt
    }
  }
`;

// コンポーネントBで利用
export const GET_ME_EMAIL = gql`
  ${CORE_ME_INFO_FIELDS}
  query GetMeInfo {
    me {
      ...CORE_ME_INFO_FIELDS
      email
    }
  }
`;
```


- ユニオン型でも共通のフィールドの場合はインラインフラグメント外に書くこと
```gql

// NG
export const REPORT_CHANNEL = gql`
  mutation ReportChannel($input: ReportInput!) {
    report(input: $input){
      ... on ErrorUnauthorized{
        message
      }
      ... on ErrorNotFound{
        message
      }
      ... on ErrorValidationFailed{
        message
      }
      ... on ErrorInternal{
        message
      }
      ... on FanUserError{
        message
      }
    }
}`

// OK
export const REPORT_CHANNEL = gql`
  mutation ReportChannel($input: ReportInput!) {
   report(input: $input){
      message
   }
 }`

```

- root_queryでidを取得できるschemaは必ずidを取得すること。apollo clientはidを使って、cacheの正規化を行い、重複する形状のクエリだった場合、前回のリクエストを結果を使い回すので、idがないとcacheの正規を行えず、不要にリクエストが走ることになる。


id一緒だー！！cachemergeしとこ！ってなる
// OK
```gql
export const CORE_ME_INFO_FIELDS = gql`
  fragment CoreMeInfo on Me {
    id
  }
`;

// コンポーネントAで利用
export const GET_ME_INFO = gql`
  ${CORE_ME_INFO_FIELDS}
  query GetMeInfo {
    me {
      ...CORE_ME_INFO_FIELDS
      name
    }
  }
`;

// コンポーネントBで利用
export const GET_ME_EMAIL = gql`
  ${CORE_ME_INFO_FIELDS}
  query GetMeInfo {
    me {
      ...CORE_ME_INFO_FIELDS
      email
    }
  }
`;
```

idないと前回のcache dataがパージされる
```gql
// NG
// コンポーネントAで利用
export const GET_ME_INFO = gql`
  ${CORE_ME_INFO_FIELDS}
  query GetMeInfo {
    me {
      name
    }
  }
`;

// コンポーネントBで利用
export const GET_ME_EMAIL = gql`
  ${CORE_ME_INFO_FIELDS}
  query GetMeInfo {
    me {
      email
    }
  }
`;
```

- idないけど開発者が意思を持ってmergeすることもできる
```ts
export const client = new ApolloClient({
  uri: process.env.GRAPHQL_ENDPOINT || 'http://localhost:4000/query',
  cache: new InMemoryCache({
    typePolicies:{
      me:{
        merge: true,
      }
    }
  }),
})

```