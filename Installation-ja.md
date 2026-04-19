# インストールガイド

[English](Installation.md) | **日本語**

このガイドでは、ライブラリのセットアップ、CLIツール、プロジェクト設定を含むKotlinJsonUIの完全なインストールプロセスについて説明します。

## 前提条件

KotlinJsonUIをインストールする前に、以下があることを確認してください：

### 必須
- **Android Studio**: Arctic Fox (2020.3.1) 以降
- **Kotlin**: 1.8.0 以降
- **Android SDK**: API レベル 24 (Android 7.0) 以上
- **Gradle**: 7.0 以降

### CLIツール用
- **Ruby**: 2.7 以降
- **Bundler**: 2.0 以降
- **Node.js**: 14.0 以降（ホットリロード用）
- **Git**: リポジトリのクローン用

### Jetpack Composeプロジェクト用
- **Jetpack Compose BOM**: 2024.02.00 以降
- **Kotlin Compiler Extension**: 1.5.0 以降

## インストール方法

### 方法1: クイックスタート（推奨）

#### ワンラインインストール

```bash
# 自動セットアップで最新バージョンをインストール
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash

# または特定バージョンをインストール
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -v 1.0.0

# 特定のディレクトリにインストール
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -d ./my-project

# XMLモード用にインストール
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -m xml
```

ブートストラップスクリプトは自動的に：
- ✅ Rubyを確認してインストール（rbenv/rvmが利用可能な場合）
- ✅ ホットリロード用のNode.jsを確認
- ✅ kjui_toolsをダウンロードしてインストール
- ✅ すべての依存関係をセットアップ
- ✅ 環境を設定

#### プロジェクトにライブラリを追加

モジュールの`build.gradle.kts`に追加：

```kotlin
dependencies {
    implementation("io.github.tai-kimura:kotlinjsonui:1.0.0")
    
    // デバッグビルド用ダイナミックモジュール（ホットリロードサポート）
    debugImplementation("io.github.tai-kimura:kotlinjsonui-dynamic:1.0.0")
    
    // Jetpack Composeサポート用
    implementation(platform("androidx.compose:compose-bom:2024.02.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
```

#### プロジェクトを初期化

```bash
# Androidプロジェクトのルートから
kjui_tools/bin/kjui init --mode compose
```

### 方法2: 手動インストール

#### ステップ1: ライブラリセットアップ

1. **プロジェクトレベルの`build.gradle.kts`にリポジトリを追加：**

```kotlin
allprojects {
    repositories {
        google()
        mavenCentral()
    }
}
```

2. **モジュールレベルの`build.gradle.kts`に依存関係を追加：**

```kotlin
android {
    compileSdk = 34
    
    defaultConfig {
        minSdk = 24
        targetSdk = 34
    }
    
    buildFeatures {
        compose = true  // Composeプロジェクト用
        viewBinding = true  // XMLプロジェクト用
    }
    
    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.8"
    }
}

dependencies {
    // コアライブラリ
    implementation("io.github.tai-kimura:kotlinjsonui:1.0.0")
    
    // デバッグビルド用ダイナミックモジュール
    debugImplementation("io.github.tai-kimura:kotlinjsonui-dynamic:1.0.0")
    
    // Composeプロジェクト用
    val composeBom = platform("androidx.compose:compose-bom:2024.02.00")
    implementation(composeBom)
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.activity:activity-compose:1.8.2")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
    
    // XMLプロジェクト用
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.11.0")
    implementation("androidx.constraintlayout:constraintlayout:2.1.4")
    
    // 画像読み込み
    implementation("io.coil-kt:coil-compose:2.5.0")  // Compose用
    implementation("com.github.bumptech.glide:glide:4.16.0")  // XML用
    
    // ネットワーキング（オプション）
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")
    
    // デバッグツール
    debugImplementation("androidx.compose.ui:ui-tooling")
}
```

#### ステップ2: CLIツールセットアップ

1. **Ruby をインストール（まだインストールされていない場合）：**

```bash
# macOS
brew install ruby

# Ubuntu/Debian
sudo apt-get install ruby-full

# Windows（RubyInstallerを使用）
# https://rubyinstaller.org/ からダウンロード
```

2. **Bundlerをインストール：**

```bash
gem install bundler
```

3. **KotlinJsonUIツールをクローンしてセットアップ：**

```bash
# リポジトリをクローン
git clone https://github.com/Tai-Kimura/KotlinJsonUI.git
cd KotlinJsonUI/kjui_tools

# 依存関係をインストール
bundle install

# シンボリックリンクを作成（オプション）
sudo ln -s $(pwd)/bin/kjui /usr/local/bin/kjui

# またはPATHに追加
echo 'export PATH="$PATH:'$(pwd)'/bin"' >> ~/.bashrc
source ~/.bashrc
```

#### ステップ3: アプリケーションを初期化

1. **ApplicationクラスでKotlinJsonUIを初期化：**

```kotlin
// MyApplication.kt
import android.app.Application
import com.kotlinjsonui.core.KotlinJsonUI

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        
        // KotlinJsonUIを初期化
        KotlinJsonUI.initialize(this)
    }
}
```

2. **AndroidManifest.xmlを更新：**

```xml
<application
    android:name=".MyApplication"
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:theme="@style/Theme.MyApp">
    
    <!-- ホットリロードサポート用 -->
    <uses-library
        android:name="org.apache.http.legacy"
        android:required="false" />
        
    <!-- あなたのアクティビティ -->
    
</application>

<!-- ホットリロードネットワーク権限用 -->
<uses-permission android:name="android.permission.INTERNET" />
```

## プロジェクトセットアップ

### 新規プロジェクトの場合

1. **Android Studioで新しいAndroidプロジェクトを作成**

2. **KotlinJsonUIを初期化：**

```bash
cd /path/to/your/project
kjui init --mode compose --name MyApp --package com.example.myapp
```

3. **プロジェクト構造をセットアップ：**

```bash
kjui setup
```

これにより以下が作成されます：
```
YourProject/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── assets/
│   │       │   ├── Layouts/
│   │       │   └── Styles/
│   │       └── kotlin/
│   │           ├── views/
│   │           ├── viewmodels/
│   │           └── data/
│   └── build.gradle.kts
├── kjui.config.json
└── ...
```

### 既存のプロジェクトの場合

1. **依存関係を追加**（上記の手動インストールを参照）

2. **設定ファイルを作成：**

```bash
kjui init --mode compose
```

3. **既存のビューを段階的に移行：**

```bash
# 既存のアクティビティ用のラッパーを生成
kjui g view MainActivity --wrap-existing
```

## 設定

### `kjui.config.json`を作成

```json
{
  "project_name": "MyApp",
  "mode": "compose",
  "package": "com.example.myapp",
  "min_sdk": 24,
  "target_sdk": 34,
  "layouts_directory": "app/src/main/assets/Layouts",
  "styles_directory": "app/src/main/assets/Styles",
  "output": {
    "compose": {
      "views": "app/src/main/kotlin/com/example/myapp/views",
      "viewmodels": "app/src/main/kotlin/com/example/myapp/viewmodels",
      "data": "app/src/main/kotlin/com/example/myapp/data"
    }
  },
  "hotload": {
    "enabled": true,
    "port": 8080,
    "auto_start": false
  },
  "features": {
    "data_binding": true,
    "dynamic_mode": true,
    "custom_components": true
  }
}
```

## プラットフォーム固有のセットアップ

### Jetpack Composeセットアップ

```kotlin
// MainActivity.kt
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import com.kotlinjsonui.core.KotlinJsonUI

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        setContent {
            MyAppTheme {
                // あなたのComposeコンテンツ
                MainView()
            }
        }
    }
}
```

### Android Views (XML) セットアップ

```kotlin
// MainActivity.kt
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import com.kotlinjsonui.core.KotlinJsonUI

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        // JSONレイアウトを読み込み
        val binding = KotlinJsonUI.loadLayout(this, "main_activity")
        setContentView(binding.root)
    }
}
```

## インストールの確認

### 1. CLIツールを確認

```bash
# バージョンを確認
kjui version

# 診断を実行
kjui doctor

# 期待される出力：
# ✓ Ruby version: 3.0.0
# ✓ Bundler version: 2.3.0
# ✓ Node.js version: 18.0.0
# ✓ Android SDK found
# ✓ Gradle found
```

### 2. テストビューを作成

```bash
# テストビューを生成
kjui g view TestView

# ビルド
kjui build

# ホットリロードを開始
kjui hotload listen
```

### 3. アプリでテスト

```kotlin
// アクティビティ/Composeに追加
TestView()  // Compose用
// または
KotlinJsonUI.loadLayout(this, "test_view")  // XML用
```

## トラブルシューティング

### よくある問題

**Gradle同期失敗：**
```kotlin
// 正しいリポジトリがあることを確認
repositories {
    google()
    mavenCentral()
}
```

**CLIコマンドが見つからない：**
```bash
# フルパスを使用
/path/to/kjui_tools/bin/kjui <command>

# またはPATHに永続的に追加
echo 'export PATH="$PATH:/path/to/kjui_tools/bin"' >> ~/.bashrc
```

**Bundle install失敗：**
```bash
# 不足している依存関係をインストール
gem install bundler
bundle update --bundler

# 特定のRubyバージョンを使用
rbenv local 3.0.0
bundle install
```

**ホットリロードが接続されない：**
```bash
# ADBポートをフォワード
adb forward tcp:8080 tcp:8080

# ファイアウォール設定を確認
# デバイス/エミュレーターにインターネット権限があることを確認
```

**Composeバージョンの競合：**
```kotlin
// 一貫したバージョンのためにBOMを使用
implementation(platform("androidx.compose:compose-bom:2024.02.00"))
```

## 次のステップ

インストールが成功した後：

1. [[Quick-Start-ja]] ガイドを読む
2. [[Component-Reference-ja]] を探索
3. [[Data-Binding-ja]] について学ぶ
4. [[Hot-Reload-ja]] をセットアップ
5. [[CLI-Commands-ja]] リファレンスを確認

## KotlinJsonUIの更新

### ライブラリを更新

```kotlin
// build.gradle.ktsでバージョンを更新
implementation("io.github.tai-kimura:kotlinjsonui:1.1.0")
debugImplementation("io.github.tai-kimura:kotlinjsonui-dynamic:1.1.0")
```

### CLIツールを更新

```bash
cd /path/to/KotlinJsonUI
git pull origin main
cd kjui_tools
bundle update
```

## アンインストール

### プロジェクトから削除

1. `build.gradle.kts`から依存関係を削除
2. `kjui.config.json`を削除
3. 生成されたファイルとディレクトリを削除

### CLIツールを削除

```bash
# シンボリックリンクを削除
sudo rm /usr/local/bin/kjui

# リポジトリを削除
rm -rf /path/to/KotlinJsonUI

# PATHから削除
# ~/.bashrcを編集してPATHエクスポート行を削除
```

## サポート

- **ドキュメント**: [KotlinJsonUI Wiki](https://github.com/Tai-Kimura/KotlinJsonUI/wiki)
- **Issues**: [GitHub Issues](https://github.com/Tai-Kimura/KotlinJsonUI/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Tai-Kimura/KotlinJsonUI/discussions)

## 関連項目

- [[Quick-Start-ja]] - すばやく開始
- [[Project-Structure-ja]] - プロジェクトレイアウトの理解
- [[CLI-Commands-ja]] - 完全なCLIリファレンス
- [[Hot-Reload-ja]] - ホットリロードのセットアップ