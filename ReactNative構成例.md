今の疑問に対する答え
🔹「mobile/components がある。このままでいい？」
答え：長期的には shared/components に移動を検討した方がよいです。

理由：

components が「どの機能にも属さない共通 UI」なのであれば、それは shared 配下に置く方が役割が明確。

mobile/components という名前だと「モバイル専用の共通コンポーネント」のような意味になり曖昧で

```
/src
  /shared
    /components       ← 汎用的な UI（Button, TextInput など）
    /hooks
    /utils
    /types
    /constants

  /features
    /auth
      /components     ← ログイン画面専用UI
      /hooks
      /services       ← API通信など
      /slice.ts       ← 状態管理(RTKなど)
    /profile
      ...

  /pages
    /LoginPage
      index.tsx       ← ページのエントリーポイント
    /ProfilePage
      index.tsx

  /navigation
  /store
  /App.tsx

```