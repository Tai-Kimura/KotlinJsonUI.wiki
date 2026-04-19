[English](Component-Reference.md) | **日本語**

# コンポーネントリファレンス

このドキュメントでは、KotlinJsonUIがJetpack Composeでサポートするすべてのコンポーネントの包括的なリファレンスを提供します。

## コンポーネントタイプ

### 基本コンポーネント

#### Text（Label）
JSON `Label` を Compose `Text` にマッピング

**属性:**
| 属性 | 型 | 説明 | 例 |
|:----------|:-----|:------------|:--------|
| `text` | string | 表示テキスト | `"Hello World"` |
| `fontSize` | float | テキストサイズ（sp単位） | `16` |
| `fontColor` | string | テキストカラー（16進数） | `"#333333"` |
| `fontWeight` | string | フォントウェイト | `"bold"` |
| `textAlign` | string | テキストアライメント | `"center"` |
| `maxLines` | int | 最大行数 | `2` |
| `underline` | boolean | 下線 | `true` |
| `strikethrough` | boolean | 取り消し線 | `true` |

**例:**
```json
{
  "type": "Label",
  "text": "@{message}",
  "fontSize": 18,
  "fontColor": "#333333",
  "fontWeight": "bold"
}
```

#### Button
インタラクティブなボタンコンポーネント

**属性:**
| 属性 | 型 | 説明 | 例 |
|:----------|:-----|:------------|:--------|
| `text` | string | ボタンラベル | `"Click Me"` |
| `onclick` | string | クリックハンドラ | `"handleClick"` |
| `enabled` | boolean/string | 有効状態 | `"@{isEnabled}"` |
| `background` | string | 背景色 | `"#007AFF"` |
| `fontColor` | string | テキスト色 | `"#FFFFFF"` |
| `fontSize` | float | テキストサイズ | `16` |
| `cornerRadius` | float | 角の丸み | `8` |
| `padding` | float/array | 内部パディング | `[8, 16]` |

**例:**
```json
{
  "type": "Button",
  "text": "Submit",
  "onclick": "submitForm",
  "enabled": "@{isFormValid}",
  "background": "#007AFF",
  "cornerRadius": 8
}
```

#### Image
リソースやネットワークから画像を表示

**属性:**
| 属性 | 型 | 説明 | 例 |
|:----------|:-----|:------------|:--------|
| `src` | string | リソース名 | `"logo"` |
| `url` | string | ネットワークURL | `"@{imageUrl}"` |
| `contentMode` | string | スケールタイプ | `"aspectFit"` |
| `size` | float | 画像サイズ | `100` |
| `width` | float | 画像の幅 | `200` |
| `height` | float | 画像の高さ | `150` |
| `cornerRadius` | float | 角の丸み | `12` |

**例:**
```json
{
  "type": "Image",
  "src": "profile_pic",
  "size": 80,
  "cornerRadius": 40,
  "contentMode": "aspectFill"
}
```

### 入力コンポーネント

#### TextField
単一行テキスト入力

**属性:**
| 属性 | 型 | 説明 | 例 |
|:----------|:-----|:------------|:--------|
| `text` | string | 入力値 | `"@{username}"` |
| `hint` | string | プレースホルダー | `"Enter username"` |
| `onTextChange` | string | 変更ハンドラ | `"updateUsername"` |
| `secure` | boolean | パスワード入力 | `true` |
| `maxLength` | int | 最大文字数 | `50` |
| `keyboardType` | string | キーボードタイプ | `"email"` |
| `enabled` | boolean | 入力有効 | `true` |

**例:**
```json
{
  "type": "TextField",
  "text": "@{email}",
  "hint": "Email address",
  "onTextChange": "updateEmail",
  "keyboardType": "email"
}
```

#### TextView
複数行テキスト入力

**属性:**
| 属性 | 型 | 説明 | 例 |
|:----------|:-----|:------------|:--------|
| `text` | string | 入力値 | `"@{description}"` |
| `hint` | string | プレースホルダー | `"Enter description"` |
| `onTextChange` | string | 変更ハンドラ | `"updateDescription"` |
| `maxLines` | int | 最大行数 | `5` |
| `minLines` | int | 最小行数 | `3` |
| `editable` | boolean | 編集可能 | `true` |

**例:**
```json
{
  "type": "TextView",
  "text": "@{notes}",
  "hint": "Add your notes here",
  "minLines": 3,
  "maxLines": 10
}
```

#### Switch
トグルスイッチコンポーネント

**属性:**
| 属性 | 型 | 説明 | 例 |
|:----------|:-----|:------------|:--------|
| `isOn` | boolean/string | スイッチ状態 | `"@{isEnabled}"` |
| `onclick` | string | トグルハンドラ | `"toggleFeature"` |
| `tintColor` | string | アクティブカラー | `"#007AFF"` |
| `enabled` | boolean | スイッチ有効 | `true` |

**例:**
```json
{
  "type": "Switch",
  "isOn": "@{darkMode}",
  "onclick": "toggleDarkMode",
  "tintColor": "#007AFF"
}
```

#### Slider
値スライダーコンポーネント

**属性:**
| 属性 | 型 | 説明 | 例 |
|:----------|:-----|:------------|:--------|
| `value` | float/string | 現在値 | `"@{volume}"` |
| `minValue` | float | 最小値 | `0` |
| `maxValue` | float | 最大値 | `100` |
| `onValueChange` | string | 変更ハンドラ | `"updateVolume"` |
| `steps` | int | ステップ数 | `10` |

**例:**
```json
{
  "type": "Slider",
  "value": "@{brightness}",
  "minValue": 0,
  "maxValue": 100,
  "onValueChange": "updateBrightness"
}
```

#### CheckBox
チェックボックスコンポーネント

**属性:**
| 属性 | 型 | 説明 | 例 |
|:----------|:-----|:------------|:--------|
| `bind` | string | チェック状態 | `"@{isChecked}"` |
| `label` | string | チェックボックスラベル | `"I agree"` |
| `onValueChange` | string | 変更ハンドラ | `"toggleAgreement"` |
| `checkColor` | string | チェックカラー | `"#007AFF"` |

**例:**
```json
{
  "type": "Check",
  "bind": "@{termsAccepted}",
  "label": "I accept the terms and conditions",
  "onValueChange": "toggleTerms"
}
```

### コンテナコンポーネント

#### View
柔軟なレイアウトを持つ基本コンテナ

**属性:**
| 属性 | 型 | 説明 | 例 |
|:----------|:-----|:------------|:--------|
| `orientation` | string | レイアウト方向 | `"vertical"` |
| `padding` | float/array | 内部パディング | `16` |
| `margins` | float/array | 外部マージン | `[8, 0]` |
| `background` | string | 背景色 | `"#FFFFFF"` |
| `cornerRadius` | float | 角の丸み | `12` |
| `shadow` | object/string | シャドウ設定 | `"#000000"` |
| `align` | string | コンテンツ配置 | `"center"` |
| `child` | array | 子コンポーネント | `[...]` |

**例:**
```json
{
  "type": "View",
  "orientation": "vertical",
  "padding": 16,
  "background": "#FFFFFF",
  "cornerRadius": 12,
  "shadow": {
    "color": "#000000",
    "offsetY": 2,
    "radius": 4,
    "opacity": 0.1
  },
  "child": [
    {
      "type": "Label",
      "text": "Card Title"
    }
  ]
}
```

#### ScrollView
スクロール可能なコンテナ

**属性:**
| 属性 | 型 | 説明 | 例 |
|:----------|:-----|:------------|:--------|
| `orientation` | string | スクロール方向 | `"vertical"` |
| `horizontalScroll` | boolean | 水平スクロール | `false` |
| `child` | array | スクロール可能コンテンツ | `[...]` |

**例:**
```json
{
  "type": "ScrollView",
  "orientation": "vertical",
  "child": [
    {
      "type": "View",
      "padding": 16,
      "child": [...]
    }
  ]
}
```

### リストコンポーネント

#### Collection（LazyColumn/LazyGrid）
効率的なリスト/グリッドコンポーネント

**属性:**
| 属性 | 型 | 説明 | 例 |
|:----------|:-----|:------------|:--------|
| `bind` | string | データソース | `"@{items}"` |
| `columns` | int | グリッド列数 | `2` |
| `spacing` | float | アイテム間隔 | `8` |
| `contentPadding` | float/array | コンテンツパディング | `16` |
| `cell` | object | アイテムテンプレート | `{...}` |

**例:**
```json
{
  "type": "Collection",
  "bind": "@{products}",
  "columns": 2,
  "spacing": 8,
  "contentPadding": 16,
  "cell": {
    "type": "View",
    "padding": 8,
    "background": "#FFFFFF",
    "cornerRadius": 8,
    "child": [
      {
        "type": "Image",
        "src": "@{image}",
        "height": 120
      },
      {
        "type": "Label",
        "text": "@{name}",
        "fontSize": 16
      },
      {
        "type": "Label",
        "text": "$@{price}",
        "fontColor": "#007AFF"
      }
    ]
  }
}
```

## レイアウト属性

### サイズと位置

| 属性 | 型 | 説明 |
|:----------|:-----|:------------|
| `width` | string/float | コンポーネント幅（`"matchParent"`、`"wrapContent"`、またはdp値） |
| `height` | string/float | コンポーネント高さ |
| `weight` | float | Row/Columnでのフレックスウェイト |
| `minWidth` | float | 最小幅 |
| `maxWidth` | float | 最大幅 |
| `minHeight` | float | 最小高さ |
| `maxHeight` | float | 最大高さ |
| `aspectRatio` | float | 幅/高さ比 |

### スペーシング

| 属性 | 型 | 説明 |
|:----------|:-----|:------------|
| `padding` | float/array | 内部パディング |
| `margins` | float/array | 外部マージン |
| `paddingTop` | float | 上部パディング |
| `paddingBottom` | float | 下部パディング |
| `paddingLeft` | float | 左パディング |
| `paddingRight` | float | 右パディング |

### 視覚的外観

| 属性 | 型 | 説明 |
|:----------|:-----|:------------|
| `background` | string | 背景色 |
| `cornerRadius` | float | 角の丸み |
| `borderWidth` | float | 境界線の幅 |
| `borderColor` | string | 境界線の色 |
| `alpha` | float | 不透明度（0.0-1.0） |
| `visibility` | string | 可視状態 |

## データバインディング

### 変数バインディング
`@{variableName}` を使用してViewModelプロパティにバインド:

```json
{
  "type": "Label",
  "text": "@{userName}",
  "visibility": "@{isLoggedIn ? 'visible' : 'gone'}"
}
```

### テキスト補間
静的テキストと変数を組み合わせ:

```json
{
  "type": "Label",
  "text": "Welcome, @{firstName} @{lastName}!"
}
```

### 条件式
条件値に三項演算子を使用:

```json
{
  "type": "Button",
  "text": "@{isLoading ? 'Loading...' : 'Submit'}",
  "enabled": "@{!isLoading}"
}
```

## イベント処理

イベントはViewModelメソッドにマッピングされます:

| イベント | 説明 | 例 |
|:------|:------------|:--------|
| `onclick` | クリック/タップイベント | `"handleClick"` |
| `onTextChange` | テキスト入力変更 | `"updateText"` |
| `onValueChange` | 値変更 | `"updateValue"` |
| `onCheckedChange` | トグル変更 | `"toggleState"` |

## プラットフォーム注記

### Compose固有の機能
- JSON属性からModifierが構築される
- ViewModel経由の状態管理
- JSONからComposable関数を生成

### 制限事項
- 一部のUIKit/SwiftUI機能は直接的なCompose相当物がない場合がある
- カスタムジェスチャー認識機能には追加実装が必要
- 複雑なアニメーションにはカスタムコードが必要

## ベストプラクティス

1. **データバインディングを使用** 動的コンテンツのため
2. **ネストを最小化** パフォーマンス向上のため
3. **コンポーネントを再利用** includeを使って
4. **リストを最適化** 適切なキーで
5. **デバイスでテスト** 正確なレンダリングのため