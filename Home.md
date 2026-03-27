CI上のE2Eテストが成功時しても14分かかる
失敗テストがあると30分以上かかる

Playwright設定を以下のように変更:
.github/workflows/test-frontend.yml

e2eしかないので、CIにPlayWright追加

playwright.config.ts追加

workers: 1 → 4: 78テストのシリアル実行を4並列に。
retries: 2 → 1: 失敗テスト1件あたりのタイムアウトペナルティを 60s×3回=180s から 60s×2回=120s にする

