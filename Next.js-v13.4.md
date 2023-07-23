# Server Components and Client Components

| 実行したいこと | Server Components | Client Components |
| :--- | :--- | :--- |
| データフェッチ | ⭕  | ⚠️ |
| バックエンドリソースへのアクセス | ⭕ | ❌ |
| 秘密情報のサーバー保管 | ⭕ | ❌ |
| サーバー上で大きな依存関係を維持する | ⭕ | ❌ |
| イベントリスナーの追加（onClick、onChangeなど） | ❌ | ⭕ |
| 状態管理、ライフサイクルの追加（useState、useReducer、useEffectなど） | ❌ | ⭕ |
| ブラウザAPIの利用 | ❌ | ⭕ |
| クラスコンポーネントの使用 | ❌ | ⭕ |



## Data Fetching
Client Components でデータを取得することは可能ですが、クライアントでデータを取得する特別な理由がない限り、Server Components でデータを取得することをお勧めします。データ取得をサーバーに移行すると、パフォーマンスと UX が向上します。

## Passing props from Server to Client Components (Serialization)
Server Components から Client Components に渡される props は、シリアライズ可能である必要があります。これは、関数、日付などの値を Client Components に直接渡すことができないということです。


## [useRouter](https://nextjs.org/docs/app/api-reference/functions/use-router#userouter)

# Nested layout

# Dynamic segment + genereatStaticParams

# Streeaming HTML
