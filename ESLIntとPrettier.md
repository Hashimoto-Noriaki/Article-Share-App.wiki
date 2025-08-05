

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

