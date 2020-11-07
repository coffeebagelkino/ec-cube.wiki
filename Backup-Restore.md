# DBのバックアップ
## 開発(Docker)
あとで書きたい

## 本番(sakura-server)
**PHPMyAdminのエクスポート機能を利用する**
1. さくらのレンタルサーバコントロールパネルよりPHPMyAdminへログイン
2. `データベース: coffeebagelkino_eccube4`のエクスポート画面を開く
3. エクスポート方法で詳細を選択
4. 生成オプションで追加コマンド、`DROPTABLE/TRIGGERコマンドを追加する`をチェック
5. 実行

# DBのレストア
## 開発(Docker)
あとで書きたい

## 本番(sakura-server)
あとで書きたい