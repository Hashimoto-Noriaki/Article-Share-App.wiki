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
PR作成                                                                                                                               
    ↓                                                                                                                                  
  GitHub Actions (pr-review-auto.yml)
    ↓                                                                                                                                  
  claude-code-action@v1 + /review-pr スキル
    ↓                                                                                                                                  
    ├─ code-quality-reviewer   (並列)
    ├─ performance-reviewer     (並列)                                                                                                 
    ├─ security-reviewer        (並列)
    ├─ test-coverage-reviewer   (並列)                                                                                                 
    └─ documentation-reviewer   (並列)
    ↓                                                                                                                                  
  PRコメント + インラインコメント投稿
                                                                                                                                       
  主要コンポーネント

  1. GitHub Actions ワークフロー (.github/workflows/pr-review-auto.yml)                                                                
  - PR作成時に自動トリガー（更新時はノイズ回避で除外）
  - anthropics/claude-code-action@v1 を使用                                                                                            
  - 25分タイムアウト、OAuth認証
                                                                                                                                       
  2. /review-pr スキル (.claude/commands/review-pr.md)
  - レビューのオーケストレーター                                                                                                       
  - PRの差分を取得し、5つの専門エージェントを並列起動                                                                                  
  - 結果を統合してPRにコメント投稿                   
  - mcp__github_inline_comment__create_inline_comment でインラインコメントも可能                                                       
                                                                                                                                       
  3. 5つの専門レビューエージェント (.claude/agents/)  

```

─────────────────────┬───────────────────────────────────────────────────────┐                                                   
  │      エージェント      │                         観点                          │
  ├────────────────────────┼───────────────────────────────────────────────────────┤
  │ code-quality-reviewer  │ クリーンコード、命名規約、DRY、Biome/Ruff準拠         │
  ├────────────────────────┼───────────────────────────────────────────────────────┤
  │ performance-reviewer   │ O(n²)検出、N+1問題、Next.js SSR最適化、BigQueryクエリ │                                                   
  ├────────────────────────┼───────────────────────────────────────────────────────┤                                                   
  │ security-reviewer      │ OWASP Top 10、認証/認可、シークレット管理、XSS/CSRF   │                                                   
  ├────────────────────────┼───────────────────────────────────────────────────────┤                                                   
  │ test-coverage-reviewer │ テストカバレッジ、Bun test/pytest、AAA パターン       │
  ├────────────────────────┼───────────────────────────────────────────────────────┤                                                   
  │ documentation-reviewer │ CLAUDE.md正確性、JSDoc、READMEの整合性                │
  └────────────────────────┴───────────────────────────────────────────────────────┘                                                   
                  
  各エージェントは Critical / High / Medium / Low の優先度でissueを分類し、最終的にマージ可否を判定します。                            
                  
  4. 補助機能                                                                                                                          
  - .github/workflows/claude.yml — PRやIssueで @claude メンションすると対話的にClaude Codeを呼び出せる

# ci
workflowsの中身
claude.yml                 │ Claude Code関連のCI          │                                                                           
  ├────────────────────────────┼──────────────────────────────┤                                                                             
  │ lint-frontend.yml          │ フロントエンドのリント       │
  ├────────────────────────────┼──────────────────────────────┤                                                                             
  │ pr-review-auto.yml         │ PR自動レビュー               │                                                                           
  ├────────────────────────────┼──────────────────────────────┤
  │ prefect_ci.yml             │ PrefectのCI                  │
  ├────────────────────────────┼──────────────────────────────┤                                                                             
  │ review-notify.yml          │ レビュー通知                 │
  ├────────────────────────────┼──────────────────────────────┤                                                                             
  │ review-reminder.yml        │ レビューリマインダー         │                                                                           
  ├────────────────────────────┼──────────────────────────────┤
  │ test-frontend.yml          │ フロントエンドのテスト       │
  ├────────────────────────────┼──────────────────────────────┤                                                                             
  │ weekly-release-summary.yml │ 週次リリースサマリー  
