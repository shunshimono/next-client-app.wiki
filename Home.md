# コーディング規約

## GraphQLについて

### ファイル命名規則
- 今後バックエンド側がパフォーマンス的な観点でschema確認を行う可能性を含め、探しやすいように命名はroot_query,root_mutationに合わせる
- ex...
`me.ts`
`artist.ts`
`topCarousels.ts`

#### お気持ち
tsファイルに記載すると、codegenの設定だったり、必要以上にファイルを増やさなくてもよく簡潔ではあるが、簡潔だからこそ「おやこんなところクエリが。。。」となる可能性があり、自分としては、.gqlファイルに定義し分離を行い中央集権的に管理したい


### 各画面またはコンポーネントで利用するquery,mutation（以下queryで統一。※mutationの場合はその言葉に読み替えてください）の定義方法について

- me schemaを利用する場合は、me.tsにqueryを定義する
- ex...
```gql
query GET_ME{
  me {
    birthDay
  }
}

```