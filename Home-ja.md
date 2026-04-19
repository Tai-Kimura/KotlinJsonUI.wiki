# KotlinJsonUI 1.0.2

[English](Home.md) | **日本語**

**Android Views と Jetpack Compose の両方をサポートする JSON 駆動 UI フレームワーク。** シンプルな JSON 定義と自動コード生成を使用してネイティブ Android インターフェースを構築します。

## 🚨 重要: バージョン 1.0.2 が必須

**必ずバージョン 1.0.2 にアップデートしてください** - このバージョンにはホットリロード機能の重要なバグ修正が含まれています。このアップデートなしではホットリロードが正しく動作しません。

## 🎉 1.0.2 の新機能

### 重要なバグ修正
- **🔥 ホットリロード修正**: ホットリロードが正常に機能しない重大な問題を修正
- **🛠️ 安定性の改善**: フレームワーク全体の安定性を向上

### バージョン 1.0.0 の機能

### 完全なフレームワークリリース
- **🏗️ デュアルプラットフォームアーキテクチャ**: Android Views と Jetpack Compose の完全サポート
- **📊 35以上のコンポーネント**: 動的レンダリングを備えた完全なコンポーネントライブラリ
- **🔄 ダイナミックモードサポート**: リビルドせずにリアルタイム UI 更新（デバッグビルド）
- **🛠️ CLI ツール**: プロジェクト管理のための包括的な kjui コマンドラインツール
- **🔥 ホットリロード**: 開発中の即座の UI 更新

## 🚀 主要機能

### デュアルプラットフォームサポート
JSON で一度書けば、Android Views と Jetpack Compose の両方にデプロイ：
- **統一された JSON フォーマット** - 単一の定義が両方のプラットフォームで動作
- **自動コード生成** - ViewModel とデータモデルが自動的に作成
- **スマートモード切り替え** - 開発用ダイナミックモード、本番用スタティックモード
- **完全な機能パリティ** - すべてのコンポーネントが両プラットフォームでシームレスに動作

### モダンアーキテクチャ
- **構造化されたコードベース** - Android Views と Compose 実装の明確な分離
- **強化された CLI ツール** - プロジェクトセットアップ、コード生成、ホットリロード用の `kjui_tools`
- **最適化されたパフォーマンス** - デバッグでの動的レンダリング、リリースでのコンパイル済みコード

## 📋 要件

- Android Studio Arctic Fox 以降
- Kotlin 1.8+
- Android SDK 24+（Android 7.0+）
- Jetpack Compose BOM 2024.02.00+（Compose モード用）
- Ruby 2.7+（CLI ツール用）
- Node.js 14+（ホットリロード用）

## 🎯 クイックスタート

### 1. プロジェクトに KotlinJsonUI を追加

モジュールの `build.gradle.kts` に追加：
```gradle
dependencies {
    implementation("io.github.tai-kimura:kotlinjsonui:1.0.2")
    
    // デバッグビルド用ダイナミックモジュール（ホットリロードサポート）
    debugImplementation("io.github.tai-kimura:kotlinjsonui-dynamic:1.0.2")
```

### 2. CLI ツールをインストール

```bash
# ワンラインインストーラー（推奨）
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash

# または特定バージョンをインストール（ホットリロードには 1.0.2 が必須）
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -v 1.0.2
```

インストーラーは Ruby セットアップ、依存関係、設定を自動的に処理します。

### 3. プロジェクトを初期化

```bash
# プラットフォームを選択
kjui init --mode compose    # Jetpack Compose のみ
kjui init --mode xml        # Android Views のみ  
kjui init --mode all        # 両方のプラットフォーム

# プロジェクト構造をセットアップ
kjui setup
```

### 4. 最初のビューを作成

**Jetpack Compose の場合：**
```bash
kjui g view HomeView --root
```

これにより生成されるもの：
- `views/home_view/HomeView.kt` - Compose ビュー
- `viewmodels/HomeViewViewModel.kt` - ビジネスロジックを持つ ViewModel
- `data/HomeViewData.kt` - データモデル
- `assets/Layouts/home_view.json` - JSON レイアウト定義

### 5. レイアウトを定義

`assets/Layouts/home_view.json` を編集：
```json
{
  "type": "SafeAreaView",
  "id": "main_container",
  "background": "#FFFFFF",
  "child": [
    {
      "type": "Label",
      "id": "welcome_text",
      "text": "KotlinJsonUI へようこそ！",
      "fontSize": 24,
      "fontColor": "#000000",
      "textAlign": "Center"
    },
    {
      "type": "Button",
      "id": "get_started",
      "text": "はじめる",
      "onclick": "handleGetStarted",
      "background": "#007AFF",
      "fontColor": "#FFFFFF",
      "cornerRadius": 8,
      "padding": [12, 24]
    }
  ]
}
```

### 6. ビルドと実行

```bash
# JSON からコードを生成
kjui build

# 即座の更新のためにホットリロードを開始
kjui hotload listen
```

## 🏗️ プロジェクト構造

### Jetpack Compose モード
```
YourApp/
├── assets/
│   ├── Layouts/                  # JSON 定義
│   └── Styles/                   # 再利用可能なスタイル
├── views/                        # Compose ビュー
│   └── home_view/
│       └── HomeView.kt           # 生成されたビュー
├── viewmodels/                   # ViewModel
└── data/                         # データモデル
```

### Android Views モード
```
YourApp/
├── assets/
│   ├── Layouts/                  # JSON 定義
│   └── Styles/                   # 再利用可能なスタイル
├── views/                        # Activity/Fragment
├── bindings/                     # 生成されたバインディング
└── core/                         # ベースクラス
```

## 🔥 ホットリロード開発

再コンパイルせずに変更を即座に確認：

```bash
# サーバーを開始
kjui hotload listen

# JSON ファイルを編集 - 変更は即座に表示
# Android Views と Jetpack Compose の両方で動作
```

**⚠️ 重要な制限事項：**
- ホットリロードは Compose モードでのみ利用可能
- XML モードはホットリロードをサポートしていません

## 📱 コンポーネントサポート

すべてのコンポーネントが両プラットフォームで動作：

| コンポーネント | Android Views | Jetpack Compose |
|:---------------|:--------------|:----------------|
| Label/Text | ✅ フル | ✅ フル |
| Button | ✅ フル | ✅ フル |
| TextField | ✅ フル | ✅ フル |
| Image | ✅ フル | ✅ フル |
| ScrollView | ✅ フル | ✅ フル |
| Table/List | ✅ フル | ✅ フル |
| Collection | ✅ フル | ✅ フル |
| Switch | ✅ フル | ✅ フル |
| Slider | ✅ フル | ✅ フル |
| Progress | ✅ フル | ✅ フル |
| その他25以上... | | |

## 🎨 JSON レイアウトシステム

### 基本構造
```json
{
  "type": "View",
  "id": "my_view",
  "width": "matchParent",
  "height": "wrapContent",
  "child": [...]
}
```

### データバインディング
```json
{
  "data": [
    {
      "name": "userName",
      "class": "String",
      "defaultValue": "ゲスト"
    }
  ],
  "child": [
    {
      "type": "Label",
      "text": "@{userName}"  // 自動バインディング
    }
  ]
}
```

### スタイル
`assets/Styles/` に再利用可能なスタイルを作成：
```json
{
  "background": "#007AFF",
  "fontColor": "#FFFFFF",
  "cornerRadius": 8,
  "padding": 12
}
```

レイアウトで使用：
```json
{
  "type": "Button",
  "style": "primary_button",
  "text": "クリック"
}
```

## 🔧 CLI コマンド

```bash
# プロジェクトセットアップ
kjui init [--mode compose|xml|all]     # プロジェクト初期化
kjui setup                              # 構造作成

# ビュー生成
kjui g view <name> [--root]            # ビュー生成
kjui g collection <View>/<Cell>        # コレクションセル生成
kjui g converter <name>                # カスタムコンポーネント生成

# ビルド
kjui build [--mode compose|xml|all]    # コード生成
kjui build --clean                      # キャッシュクリアして再ビルド

# ホットリロード
kjui hotload listen                    # サーバー開始
kjui hotload stop                      # サーバー停止
```

## 🎯 ダイナミックモード（デバッグビルド）

ビルド設定に基づく自動最適化：
- **DEBUG**: ダイナミックモード - 高速開発のためランタイムで JSON を読み込み
- **RELEASE**: スタティックモード - 最適なパフォーマンスのため生成コードを使用

```kotlin
// デバッグビルドで自動
if (BuildConfig.DEBUG) {
    KotlinJsonUI.initialize(context)
    // ダイナミックビューが利用可能
}
```

## 📚 ドキュメント

### コアリファレンス
- [[All-Attributes-ja]] - すべてのコンポーネントの完全な属性リファレンス
- [[Component-Reference-ja]] - 詳細なコンポーネントドキュメント
- [[Data-Binding-ja]] - データバインディングシステムと式

### ガイド
- [[Installation-ja]] - 詳細なセットアップ手順
- [[CLI-Commands-ja]] - 完全な CLI リファレンス
- [[Hot-Reload-ja]] - ライブ開発ワークフロー
- [[Custom-Components-ja]] - カスタムコンポーネントの作成

### プラットフォーム固有
- [[Android-Views-ja]] - 従来の Android View 実装
- [[Jetpack-Compose-ja]] - モダンな Compose 実装
- [[Migration-Guide-ja]] - プラットフォーム間の移行

## 🚀 サンプルプロジェクト

### サンプルアプリ
リポジトリにはすべての機能を示す完全なサンプルアプリが含まれています：
```bash
cd sample-app
./gradlew installDebug
```

## 🔄 SwiftJsonUI からの移行

KotlinJsonUI は SwiftJsonUI と同じ JSON フォーマットを使用し、クロスプラットフォーム開発を容易にします：
1. iOS プロジェクトから JSON レイアウトをコピー
2. プラットフォーム固有の属性を調整
3. `kjui build` で Android コードを生成

## 💡 ベストプラクティス

1. **プラットフォームを選択** - 新規プロジェクトには Compose、レガシーには Views
2. **ホットリロードを使用** - UI 開発を劇的に高速化
3. **サブディレクトリで整理** - 関連レイアウトを機能でグループ化
4. **再利用可能なスタイルを作成** - 一度定義して、どこでも使用
5. **データバインディングを活用** - リアクティブ更新のため `@{}` 構文を使用

## 🐛 トラブルシューティング

**ホットリロードが動作しない：**
```bash
# サーバーステータスを確認
adb forward tcp:8080 tcp:8080
# サーバーを再起動
kjui hotload stop && kjui hotload listen
```

**ビルドエラー：**
```bash
# クリーンして再ビルド
kjui build --clean
# JSON 構文を検証
kjui validate
```

## 🔗 関連プロジェクト

### SwiftJsonUI
KotlinJsonUI の iOS 版、UIKit と SwiftUI の両方をサポート：
- **リポジトリ**: [SwiftJsonUI](https://github.com/Tai-Kimura/SwiftJsonUI)
- **Wiki**: [SwiftJsonUI ドキュメント](https://github.com/Tai-Kimura/SwiftJsonUI/wiki)
- **機能**: 同じ JSON フォーマット、クロスプラットフォーム UI 開発

## 📬 サポート

- **Issues**: [GitHub Issues](https://github.com/Tai-Kimura/KotlinJsonUI/issues)
- **Wiki**: [ドキュメント](https://github.com/Tai-Kimura/KotlinJsonUI/wiki)
- **Discussions**: [GitHub Discussions](https://github.com/Tai-Kimura/KotlinJsonUI/discussions)

## 📄 ライセンス

KotlinJsonUI は MIT ライセンスで利用可能です。