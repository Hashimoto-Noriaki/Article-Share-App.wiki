### ESLInt
```
"env": {
  "browser": true,
  "es2021": true,
  "node": true
}
```
***browser:*** ,```window```, ```document```などのグローバル変数が使える。

***es2021:***, ECMAScript 2021 機能（```Promise.allSettled```, ```??=```など）を使用可能。

***node:*** ```require```, ```process``` など Node.js 環境用グローバルが使える。


- 使用中の extends
```
"extends": [
  "eslint:recommended",
  "plugin:import/recommended",
  "plugin:unused-imports/recommended",
  "prettier"
]
```
- eslint:recommended: ESLint公式の推奨ルール（基本的なバグ防止ルールが有効）。
- plugin:import/recommended: import の構文や重複のチェック。
- plugin:unused-imports/recommended: 未使用の import や variable を検出・削除。
- prettier: Prettier と競合する ESLint のスタイル系ルールを無効にする。


### Prettier

```
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 80,
  "tabWidth": 2
}
```
項目名 | 意味 | 効果・例
-- | -- | --
"semi": true | セミコロンを付けるか | 各行末に必ず ; を追加します例：const a = 1;
"singleQuote": true | クォートの種類 | 文字列は 'シングルクォート' を使用例：'hello'
"trailingComma": "all" | 末尾のカンマの扱い | 配列・オブジェクト・関数引数でも可能な場所すべてに末尾カンマを付ける例：{ foo: 1, bar: 2, }
"printWidth": 80 | 1行の最大文字数 | 80文字を超えると自動で折り返される（整形時）
"tabWidth": 2 | インデントの幅 | スペース2個でインデントされる（VSCode でいう「スペース幅」）

