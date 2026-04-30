CI上のE2Eテストが成功時しても14分かかる
失敗テストがあると30分以上かかる

Playwright設定を以下のように変更:
.github/workflows/test-frontend.yml

e2eしかないので、CIにPlayWright追加

playwright.config.ts追加

workers: 1 → 4: 78テストのシリアル実行を4並列に。
retries: 2 → 1: 失敗テスト1件あたりのタイムアウトペナルティを 60s×3回=180s から 60s×2回=120s にする

# claude code Actions
```
                                                                                                                                       
  主要コンポーネント

  1. GitHub Actions ワークフロー (.github/workflows/pr-review-auto.yml)                                                                
  - PR作成時に自動トリガー
  - anthropics/claude-code-action@v1 を使用                                                                                            
  - 30分タイムアウト、OAuth認証
                                                                                                                                       
  2. /review-pr スキル (.claude/commands/review-pr.md)
  - レビューのオーケストレーター                                                                                                       
  - PRの差分を取得し、5つの専門エージェントを並列起動                                                                                  
  - 結果を統合してPRにコメント投稿                   
  - mcp__github_inline_comment__create_inline_comment でインラインコメントも可能                                                       
                                                                                                                                       
  3. 5つの専門レビューエージェント (.claude/agents/)  
