# K-STEP（ローカル版）

## 起動
1. `start.bat` をダブルクリック
2. ブラウザで http://localhost:5173/ が開く（黒い窓を閉じると停止）

## 設定ファイル
- Firebase の接続情報と通知用 URL は `config.js` に入っています。
- `config.js` は共有・GitHub に上げないでください（`.gitignore` 済み）。見本は `config.example.js`。

## メモ
- データは今までと同じ Firebase（Firestore）に保存されます。
- ログインできない場合: Firebase コンソール → Authentication → 設定 → 承認済みドメイン に `localhost` を追加。
- AI 分析用 JSON は「直近30日」か「表示中の月」の1か月分だけを出力します。
