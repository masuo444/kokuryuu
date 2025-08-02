# 酒造テンプレートシステム

このテンプレートシステムを使用すると、酒造のURLを提供するだけで、酒造の情報や写真を簡単に入れ替えることができます。

## 特徴

- 🏭 設定ファイル（JSON）で酒造情報を一元管理
- 🔄 URLから他の酒造の設定を読み込み可能
- 🤖 AIチャットボット（GPT + DeepL）統合
- 🌐 Google翻訳API対応（多言語サポート）
- 📱 モバイル対応レスポンシブデザイン
- ⚡ 高速表示とSEO最適化

## 使用方法

### 1. 基本設定

`brewery-config.json` ファイルを編集して酒造情報を設定します：

```json
{
  "brewery": {
    "name": "あなたの酒造名",
    "nameEn": "Your Brewery Name",
    "established": "創業年",
    "location": "住所",
    "phone": "電話番号",
    "mainBrand": "代表銘柄"
  }
}
```

### 2. 商品情報の設定

```json
{
  "products": [
    {
      "name": "商品名",
      "nameEn": "Product Name",
      "description": "商品説明",
      "price": "価格",
      "image": "商品画像のパス"
    }
  ]
}
```

### 3. URLから設定を読み込む

他の酒造の設定をURLから読み込むことができます：

```javascript
// 設定URLを指定して酒造情報を変更
changeBrewery('https://example.com/another-brewery-config.json');
```

### 4. ファイル構成

```
酒造２/
├── index.html              # メインページ
├── brewery-config.json     # 酒造設定ファイル
├── template-setup.js       # テンプレートシステム
├── css/
│   ├── style.css          # メインスタイル
│   └── ai-sakura-chatbot.css  # チャットボットスタイル
├── js/
│   ├── ai-sakura-chatbot.js   # AIチャットボット
│   ├── google-translate.js    # Google翻訳
│   └── google-translate-api.js # 翻訳API
└── netlify/functions/     # サーバーレス関数
    ├── openai-chat.js     # GPT API
    └── deepl-translate.js # DeepL API
```

## 設定項目詳細

### 酒造基本情報
- `name`: 酒造名
- `established`: 創業年
- `location`: 所在地
- `phone`: 電話番号
- `hours`: 営業時間
- `closedDays`: 定休日
- `mainBrand`: 代表銘柄

### 商品情報
- `name`: 商品名
- `type`: 商品タイプ（特選、上撰など）
- `description`: 商品説明
- `price`: 価格
- `alcoholContent`: アルコール度数
- `image`: 商品画像

### SEO設定
- `title`: ページタイトル
- `description`: メタディスクリプション
- `keywords`: キーワード

## API設定

### 環境変数（Netlify）
```
OPENAI_API_KEY=your_openai_api_key
DEEPL_API_KEY=your_deepl_api_key
GOOGLE_TRANSLATE_API_KEY=your_google_translate_api_key
```

### 機能
- **AIチャットボット**: GPT-4による専門的な酒造案内
- **多言語翻訳**: DeepL + Google翻訳による高品質翻訳
- **API状態監視**: リアルタイムでAPI接続状態を表示

## カスタマイズ

### 1. デザインのカスタマイズ
`css/style.css` でデザインを変更できます。

### 2. チャットボットのカスタマイズ
`js/ai-sakura-chatbot.js` でAIの応答や動作を調整できます。

### 3. 翻訳対応言語の追加
`js/google-translate-api.js` で対応言語を追加できます。

## デプロイ

### Netlifyでのデプロイ
1. GitHubリポジトリにコードをプッシュ
2. Netlifyでサイトを作成
3. 環境変数を設定
4. デプロイ

### 環境変数の設定
Netlifyの管理画面で以下の環境変数を設定：
- `OPENAI_API_KEY`
- `DEEPL_API_KEY`
- `GOOGLE_TRANSLATE_API_KEY`

## サンプル設定

吉源酒造場の設定例：
```json
{
  "brewery": {
    "name": "吉源酒造場",
    "nameEn": "Yoshigen Sake Brewery",
    "established": "安政元年（1854年）",
    "mainBrand": "寿齢"
  }
}
```

## トラブルシューティング

### よくある問題

1. **API接続エラー**
   - 環境変数が正しく設定されているか確認
   - APIキーの有効性を確認

2. **翻訳が動作しない**
   - Google Translate APIキーの設定を確認
   - ブラウザのJavaScriptが有効か確認

3. **設定が反映されない**
   - `brewery-config.json` の JSON形式が正しいか確認
   - ブラウザキャッシュをクリア

## サポート

問題や質問がある場合は、以下を確認してください：
1. このREADMEファイル
2. ブラウザの開発者ツールでエラーログを確認
3. 設定ファイルの形式が正しいか確認

## ライセンス

このテンプレートは自由に使用・改変できます。