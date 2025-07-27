```
/src
  /shared             ← アプリ全体で共通して使う部品・ロジック
    /components       ← 汎用UIコンポーネント（Button, TextFieldなど）
    /hooks            ← 汎用カスタムフック
    /utils            ← ユーティリティ関数
    /constants        ← 定数
    /types            ← 型定義（TypeScript）

  /features           ← 機能単位でまとめた構成（ドメイン中心）
    /auth
      /components     ← 認証専用UIコンポーネント（LoginFormなど）
      /hooks
      /screens        ← ログイン画面など
      /services       ← 認証API呼び出し
    /profile
      /components
      /screens
      /services
    ...

  /navigation         ← React Navigation の設定
  /store              ← Redux や Zustand などの状態管理
  /App.tsx





```