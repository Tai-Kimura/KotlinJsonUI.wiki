# CLIコマンド - kjuiリファレンス

[English](CLI-Commands.md) | **日本語**

`kjui`コマンドラインツールは、KotlinJsonUIプロジェクトを管理するための包括的な機能を提供します。このドキュメントでは、利用可能なすべてのコマンドとそのオプションについて説明します。

## インストール

### 自動インストール（推奨）

```bash
# Ruby環境を自動セットアップするワンライナーインストーラー
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash

# 特定バージョンをインストール
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -v 1.0.0

# カスタムディレクトリにインストール
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -d ./my-project

# XMLモード用にインストール
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -m xml

# bundle installをスキップ
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -s
```

ブートストラップインストーラーは自動的に以下を実行します：
- Rubyバージョンを確認し、必要に応じてインストール（rbenv/rvm経由）
- ホットリロード機能用のNode.jsを確認
- kjui_toolsをダウンロードしてインストール
- すべてのRuby依存関係をインストール
- 環境をセットアップ

### 手動インストール

```bash
# リポジトリをクローン
git clone https://github.com/Tai-Kimura/KotlinJsonUI.git
cd KotlinJsonUI/kjui_tools

# 依存関係をインストール
bundle install

# 実行可能にする
chmod +x bin/kjui

# PATHに追加（オプション）
export PATH="$PATH:$(pwd)/bin"
```

## グローバルオプション

これらのオプションはすべてのコマンドで利用可能です：

| オプション | 説明 |
|:----------|:-----|
| `--help`, `-h` | ヘルプメッセージを表示 |
| `--version`, `-v` | バージョン情報を表示 |
| `--debug` | デバッグ出力を有効化 |
| `--verbose` | 詳細出力を有効化 |

## コマンド概要

| コマンド | エイリアス | 説明 |
|:---------|:-----------|:-----|
| `init` | - | 新しいKotlinJsonUIプロジェクトを初期化 |
| `setup` | - | プロジェクト構造と依存関係をセットアップ |
| `generate` | `g` | ビュー、コンポーネント、その他のコードを生成 |
| `build` | `b` | プロジェクトをビルドし、JSONからコードを生成 |
| `hotload` | `hot` | ホットリロードサーバーを管理 |
| `watch` | `w` | ファイル変更を監視（計画中） |
| `validate` | - | JSON構文を検証 |
| `clean` | - | 生成されたファイルとキャッシュをクリーン |

## コマンド詳細

### kjui init

新しいKotlinJsonUIプロジェクトを初期化します。

```bash
kjui init [options]
```

**オプション：**
| オプション | 説明 | デフォルト |
|:----------|:-----|:-----------|
| `--mode MODE` | プロジェクトモード：`compose`、`xml`、または`all` | `all` |
| `--name NAME` | プロジェクト名 | 現在のディレクトリ名 |
| `--package PACKAGE` | パッケージ名 | `com.example.app` |
| `--path PATH` | プロジェクトパス | 現在のディレクトリ |
| `--skip-git` | Git初期化をスキップ | false |

**例：**
```bash
# Compose専用プロジェクトを初期化
kjui init --mode compose --name MyApp

# カスタムパッケージで初期化
kjui init --package com.company.myapp

# 特定のディレクトリで初期化
kjui init --path ~/Projects/MyApp
```

### kjui setup

プロジェクト構造をセットアップし、依存関係をインストールします。

```bash
kjui setup [options]
```

**オプション：**
| オプション | 説明 | デフォルト |
|:----------|:-----|:-----------|
| `--force` | 既存ファイルを上書き | false |
| `--skip-deps` | 依存関係のインストールをスキップ | false |
| `--mode MODE` | セットアップモード | 自動検出 |

**例：**
```bash
# 基本的なセットアップ
kjui setup

# 既存の構造を強制的に上書き
kjui setup --force

# 依存関係をインストールせずにセットアップ
kjui setup --skip-deps
```

### kjui generate (g)

様々なコンポーネントとビューを生成します。

```bash
kjui generate <type> <name> [options]
kjui g <type> <name> [options]
```

#### 生成タイプ

##### view
関連ファイルを持つ新しいビューを生成します。

```bash
kjui g view <ViewName> [options]
```

**オプション：**
| オプション | 説明 | デフォルト |
|:----------|:-----|:-----------|
| `--root` | ルートビューとして設定 | false |
| `--mode MODE` | 生成モード | 自動検出 |
| `--skip-viewmodel` | ViewModel生成をスキップ | false |
| `--skip-data` | データモデル生成をスキップ | false |
| `--template TEMPLATE` | カスタムテンプレートを使用 | - |

**例：**
```bash
# 基本的なビューを生成
kjui g view HomeView

# ルートビューを生成
kjui g view MainActivity --root

# ViewModelなしでビューを生成
kjui g view SimpleView --skip-viewmodel
```

**生成されるファイル：**
- Composeモード：
  - `views/home_view/HomeView.kt`
  - `viewmodels/HomeViewViewModel.kt`
  - `data/HomeViewData.kt`
  - `assets/Layouts/home_view.json`

- XMLモード：
  - `views/HomeActivity.kt` または `views/HomeFragment.kt`
  - `bindings/HomeBinding.kt`（ビルド後）
  - `assets/Layouts/home.json`

##### collection
セルテンプレート付きコレクションビューを生成します。

```bash
kjui g collection <ViewName>/<CellName> [options]
```

**オプション：**
| オプション | 説明 | デフォルト |
|:----------|:-----|:-----------|
| `--columns NUM` | カラム数 | 1 |
| `--orientation ORIENT` | スクロール方向 | vertical |
| `--type TYPE` | コレクションタイプ | list |

**例：**
```bash
# セル付きリストを生成
kjui g collection ProductList/ProductCell

# 2カラムのグリッドを生成
kjui g collection PhotoGrid/PhotoCell --columns 2

# 水平リストを生成
kjui g collection StoryList/StoryCell --orientation horizontal
```

##### converter
カスタムコンポーネントコンバーターを生成します。

```bash
kjui g converter <ComponentName> [options]
```

**オプション：**
| オプション | 説明 | デフォルト |
|:----------|:-----|:-----------|
| `--base BASE` | ベースコンポーネントタイプ | View |
| `--attributes ATTRS` | カスタム属性 | - |

**例：**
```bash
# カスタムカードコンポーネントを生成
kjui g converter CustomCard

# 特定のベースで生成
kjui g converter AnimatedButton --base Button

# カスタム属性付きで生成
kjui g converter BadgeView --attributes "count,color,position"
```

##### model
データモデルクラスを生成します。

```bash
kjui g model <ModelName> [options]
```

**オプション：**
| オプション | 説明 | デフォルト |
|:----------|:-----|:-----------|
| `--fields FIELDS` | モデルフィールド | - |
| `--parcelable` | Parcelableにする | false |
| `--serializable` | Serializableにする | false |

**例：**
```bash
# 基本的なモデルを生成
kjui g model User

# フィールド付きで生成
kjui g model Product --fields "id:Int,name:String,price:Double"

# Parcelableモデルを生成
kjui g model Order --parcelable
```

### kjui build (b)

プロジェクトをビルドし、JSONファイルからコードを生成します。

```bash
kjui build [options]
```

**オプション：**
| オプション | 説明 | デフォルト |
|:----------|:-----|:-----------|
| `--mode MODE` | ビルドモード | 自動検出 |
| `--clean` | ビルド前にクリーン | false |
| `--watch` | 変更を監視 | false |
| `--skip-validation` | JSON検証をスキップ | false |
| `--output PATH` | 出力ディレクトリ | デフォルトパス |

**機能：**

#### 自動リソース生成（新機能）
`kjui build`を実行すると、ツールは自動的にAndroidリソースを抽出して生成します：

- **文字列リソース**：JSONレイアウトからテキスト文字列を自動的に抽出し、`strings.xml`に追加
  - `text`、`hint`、`placeholder`、`label`、`prompt`属性の文字列を検出
  - snake_caseのリソースキーを生成
  - `res/values/strings.xml`を自動的に更新
  - 生成されたコンバーターは利用可能な場合`stringResource(R.string.xxx)`を使用

- **カラーリソース**：カラーを自動的に抽出し、`colors.xml`に追加
  - すべてのカラー関連属性のカラー値を検出
  - `res/values/colors.xml`を自動的に更新
  - 生成されたコードは利用可能な場合`colorResource(R.color.xxx)`を使用

**例：**
```bash
# 基本的なビルド
kjui build

# クリーンビルド
kjui build --clean

# ウォッチモードでビルド
kjui build --watch

# 特定のモードでビルド
kjui build --mode compose

# XMLモードでビルド（XMLレイアウトとリソースを生成）
kjui build --mode xml
```

**リソース生成の例：**
```json
// 入力: assets/Layouts/home.json
{
  "class": "Text",
  "text": "welcome_message",
  "textColor": "#FF5722"
}
```

`kjui build`実行後：
```xml
<!-- 生成: res/values/strings.xml -->
<string name="home_welcome_message">Welcome Message</string>

<!-- 生成: res/values/colors.xml -->
<color name="home_text_color">#FF5722</color>
```

```kotlin
// 生成されたComposeコードはリソースを使用
Text(
  text = stringResource(R.string.home_welcome_message),
  color = colorResource(R.color.home_text_color)
)
```

### kjui hotload (hot)

リアルタイムUI更新のためのホットリロードサーバーを管理します。

```bash
kjui hotload <action> [options]
```

**⚠️ 重要な制限事項：**
- **ホットリロードはComposeモードでのみ利用可能**
- **XMLモードはホットリロードをサポートしていません** - XMLレイアウトはビルド時に生成され、再コンパイルが必要です
- XMLプロジェクトでは、JSONファイル変更時にレイアウトを自動的に再生成するために`kjui build --watch`を使用してください

**🔧 ホットリロードに必要な設定：**

#### 1. ネットワークセキュリティ設定
`res/xml/network_security_config.xml`を作成：
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">10.0.2.2</domain>
        <domain includeSubdomains="true">localhost</domain>
        <domain includeSubdomains="true">127.0.0.1</domain>
        <domain includeSubdomains="true">192.168.0.0/16</domain>
    </domain-config>
</network-security-config>
```

#### 2. デバッグ専用AndroidManifest
`src/debug/AndroidManifest.xml`を作成：
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:networkSecurityConfig="@xml/network_security_config"
        android:usesCleartextTraffic="true">
    </application>
</manifest>
```

#### 3. ビルド設定
`build.gradle.kts`でdebug/releaseビルドタイプを設定：
```kotlin
android {
    buildTypes {
        debug {
            isDebuggable = true
            isMinifyEnabled = false
            applicationIdSuffix = ".debug"
            
            // デバッグビルドでホットリロードを有効化
            buildConfigField("boolean", "ENABLE_HOT_RELOAD", "true")
        }
        
        release {
            isDebuggable = false
            isMinifyEnabled = true
            
            // リリースビルドでホットリロードを無効化
            buildConfigField("boolean", "ENABLE_HOT_RELOAD", "false")
        }
    }
    
    // オプション：異なる環境用のフレーバーを追加
    flavorDimensions += "environment"
    productFlavors {
        create("dev") {
            dimension = "environment"
            applicationIdSuffix = ".dev"
            buildConfigField("String", "API_BASE_URL", "\"http://localhost:8080\"")
        }
        create("prod") {
            dimension = "environment"
            buildConfigField("String", "API_BASE_URL", "\"https://api.example.com\"")
        }
    }
}

#### アクション

##### listen
ホットリロードサーバーを開始します（Composeモードのみ）。

```bash
kjui hotload listen [options]
```

**オプション：**
| オプション | 説明 | デフォルト |
|:----------|:-----|:-----------|
| `--port PORT` | サーバーポート | 8080 |
| `--host HOST` | サーバーホスト | localhost |
| `--layouts PATH` | レイアウトディレクトリ | assets/Layouts |
| `--styles PATH` | スタイルディレクトリ | assets/Styles |

**例：**
```bash
# デフォルトポートでサーバーを開始（Composeモードのみ）
kjui hotload listen

# カスタムポートで開始
kjui hotload listen --port 3000

# カスタムパスを指定
kjui hotload listen --layouts ./custom/layouts
```

**モード互換性：**
| モード | ホットリロードサポート | 代替方法 |
|:-------|:----------------------|:---------|
| Compose | ✅ フルサポート | `kjui hotload listen`を使用 |
| XML | ❌ サポートなし | `kjui build --watch` + リビルドを使用 |
| Hybrid | ⚠️ Composeビューのみ | XMLビューはリビルドが必要 |

##### stop
ホットリロードサーバーを停止します。

```bash
kjui hotload stop
```

##### status
サーバーステータスを確認します。

```bash
kjui hotload status
```

##### restart
ホットリロードサーバーを再起動します。

```bash
kjui hotload restart [options]
```

### kjui validate

JSON構文と構造を検証します。

```bash
kjui validate [paths...] [options]
```

**オプション：**
| オプション | 説明 | デフォルト |
|:----------|:-----|:-----------|
| `--strict` | 厳密な検証 | false |
| `--fix` | 問題を自動修正 | false |
| `--format` | JSONをフォーマット | false |

**例：**
```bash
# すべてのレイアウトを検証
kjui validate

# 特定のファイルを検証
kjui validate assets/Layouts/home.json

# 自動修正付きで検証
kjui validate --fix

# 検証とフォーマット
kjui validate --format
```

### kjui clean

生成されたファイルとキャッシュをクリーンします。

```bash
kjui clean [options]
```

**オプション：**
| オプション | 説明 | デフォルト |
|:----------|:-----|:-----------|
| `--all` | すべてをクリーン | false |
| `--cache` | キャッシュのみクリーン | false |
| `--generated` | 生成されたファイルのみクリーン | false |
| `--force` | 確認なしで強制クリーン | false |

**例：**
```bash
# 基本的なクリーン
kjui clean

# すべてをクリーン
kjui clean --all

# キャッシュのみクリーン
kjui clean --cache

# 確認なしで強制クリーン
kjui clean --force
```

## 設定ファイル

プロジェクトルートに`kjui.config.json`を作成：

```json
{
  "project_name": "MyApp",
  "mode": "compose",
  "package": "com.example.myapp",
  "layouts_directory": "assets/Layouts",
  "styles_directory": "assets/Styles",
  "output": {
    "compose": {
      "views": "src/main/kotlin/views",
      "viewmodels": "src/main/kotlin/viewmodels",
      "data": "src/main/kotlin/data"
    },
    "xml": {
      "views": "src/main/kotlin/views",
      "bindings": "src/main/kotlin/bindings"
    }
  },
  "hotload": {
    "enabled": true,
    "port": 8080,
    "auto_start": true
  },
  "build": {
    "auto_format": true,
    "validate": true,
    "optimize": true
  }
}
```

## 環境変数

| 変数 | 説明 | デフォルト |
|:-----|:-----|:-----------|
| `KJUI_MODE` | デフォルトプロジェクトモード | - |
| `KJUI_CONFIG` | 設定ファイルパス | `kjui.config.json` |
| `KJUI_DEBUG` | デバッグモードを有効化 | false |
| `KJUI_CACHE_DIR` | キャッシュディレクトリ | `.kjui_cache` |
| `KJUI_TEMPLATES_DIR` | テンプレートディレクトリ | - |

## 異なるプロジェクトタイプでの作業

### Jetpack Composeプロジェクト

```bash
# 初期化
kjui init --mode compose

# Composeビューを生成
kjui g view HomeScreen

# Compose用にビルド
kjui build --mode compose

# ホットリロードを開始
kjui hotload listen
```

### Android Views（XML）プロジェクト

```bash
# 初期化
kjui init --mode xml

# Activityを生成
kjui g view MainActivity --root

# XML用にビルド
kjui build --mode xml
```

### ハイブリッドプロジェクト

```bash
# 両方用に初期化
kjui init --mode all

# 特定のモードで生成
kjui g view ComposeScreen --mode compose
kjui g view XmlActivity --mode xml

# すべてをビルド
kjui build --mode all
```

## 高度な使用方法

### カスタムテンプレート

`.kjui_templates/`にカスタムテンプレートを作成：

```bash
# テンプレートディレクトリを作成
mkdir -p .kjui_templates/view

# カスタムテンプレートを作成
cat > .kjui_templates/view/custom_view.kt.erb << 'EOF'
package <%= package %>.views

@Composable
fun <%= name %>() {
    // カスタム実装
}
EOF

# カスタムテンプレートを使用
kjui g view MyView --template custom_view
```

### バッチ操作

```bash
# 複数のビューを生成
for view in Home Profile Settings; do
  kjui g view $view
done

# ビルドと監視
kjui build --watch &
kjui hotload listen
```

### CI/CD統合

```bash
# CIビルドスクリプト
#!/bin/bash
kjui clean --all --force
kjui validate --strict
kjui build --mode release --clean
```

## トラブルシューティング

### よくある問題

**コマンドが見つからない：**
```bash
# kjuiがPATHにあることを確認
export PATH="$PATH:/path/to/kjui_tools/bin"

# またはフルパスを使用
/path/to/kjui_tools/bin/kjui <command>
```

**パーミッション拒否：**
```bash
# 実行可能にする
chmod +x bin/kjui
```

**Bundleがインストールされていない：**
```bash
# Ruby依存関係をインストール
bundle install

# または特定のRubyバージョンで
rbenv exec bundle install
```

**ホットリロード接続失敗：**
```bash
# ADBフォワードを確認
adb forward tcp:8080 tcp:8080

# サーバーステータスを確認
kjui hotload status

# サーバーを再起動
kjui hotload restart
```

## ベストプラクティス

1. **設定ファイルを使用** - `kjui.config.json`でプロジェクト設定を定義
2. **ビルド前に検証** - 早期にエラーをキャッチするために`kjui validate`を実行
3. **定期的にクリーンビルド** - フレッシュビルドのために`kjui build --clean`を使用
4. **開発でホットリロードを使用** - UI反復を大幅に高速化
5. **レイアウトを整理** - 機能ベースの整理にサブディレクトリを使用
6. **生成されたファイルをバージョン管理** - 一貫性のために生成されたコードをコミット

## 関連項目

- [[Installation]] - 詳細なインストールガイド
- [[Project-Structure]] - プロジェクトレイアウトの理解
- [[Hot-Reload]] - ホットリロードのセットアップと使用
- [[All-Attributes]] - 完全な属性リファレンス
- [[Component-Reference]] - コンポーネントドキュメント