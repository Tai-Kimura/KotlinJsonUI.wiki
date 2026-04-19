[English](All-Attributes.md) | **日本語**

# 全属性 - KotlinJsonUI 完全リファレンス

このドキュメントは、KotlinJsonUIフレームワークで利用可能なすべての属性の包括的なリファレンスを、カテゴリとコンポーネントタイプ別に整理して提供します。

## 目次
- [共通属性](#共通属性)
- [コンポーネント固有属性](#コンポーネント固有属性)
- [プラットフォーム固有注記](#プラットフォーム固有注記)

## 共通属性

これらの属性は、KotlinJsonUIのほとんど/すべてのコンポーネントで利用可能です。

### コア識別と構造

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `id` | string | ビューの一意識別子 | - | ✅ | ✅ |
| `type` | string | ビュータイプ名（例："View"、"Button"、"Label"） | 必須 | ✅ | ✅ |
| `include` | string | インクルードするJSONファイルのパス | - | ✅ | ✅ |
| `style` | string | 適用するスタイルファイル名 | - | ✅ | ✅ |
| `propertyName` | string | データバインディング用のidの代替 | - | ✅ | ✅ |
| `binding` | string/object | データバインディング設定 | - | ✅ | ✅ |
| `binding_id` | string | インクルードされたビューバインディングの一意識別子 | - | ✅ | ✅ |
| `binding_group` | string | バッチ更新のための関連バインディングのグループ化 | - | ✅ | ✅ |
| `tag` | integer | 識別用のビュータグ | - | ✅ | ✅ |
| `child` | array | 子ビュー定義の配列 | - | ✅ | ✅ |
| `variables` | object | 動的コンテンツのための変数 | - | ✅ | ✅ |

### レイアウトと位置決め

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `width` | float/string | ビュー幅（"matchParent"、"wrapContent"、または数値） | 必須 | ✅ | ✅ |
| `height` | float/string | ビュー高さ（"matchParent"、"wrapContent"、または数値） | 必須 | ✅ | ✅ |
| `minWidth` | float | 最小幅制約 | - | ✅ | ✅ |
| `maxWidth` | float | 最大幅制約 | - | ✅ | ✅ |
| `minHeight` | float | 最小高さ制約 | - | ✅ | ✅ |
| `maxHeight` | float | 最大高さ制約 | - | ✅ | ✅ |
| `widthWeight` | float | ウェイト付きレイアウトの幅比率 | - | ✅ | ✅ |
| `heightWeight` | float | ウェイト付きレイアウトの高さ比率 | - | ✅ | ✅ |
| `aspectWidth` | float | アスペクト比の幅コンポーネント | - | ✅ | ✅ |
| `aspectHeight` | float | アスペクト比の高さコンポーネント | - | ✅ | ✅ |
| `weight` | float | リニアレイアウトウェイト | - | ✅ | ✅ |
| `fillMaxSize` | boolean | 利用可能スペースを埋める | false | ✅ | - |
| `fillMaxWidth` | boolean | 利用可能幅を埋める | false | ✅ | - |
| `fillMaxHeight` | boolean | 利用可能高さを埋める | false | ✅ | - |

### マージンとパディング

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `margins` | array/float | 全辺のマージン [上、右、下、左] または単一値 | - | ✅ | ✅ |
| `margin` | float/array | マージンの代替構文 | - | ✅ | ✅ |
| `leftMargin` | float | 左マージン | - | ✅ | ✅ |
| `rightMargin` | float | 右マージン | - | ✅ | ✅ |
| `topMargin` | float | 上マージン | - | ✅ | ✅ |
| `bottomMargin` | float | 下マージン | - | ✅ | ✅ |
| `startMargin` | float | 開始マージン（RTL対応） | - | ✅ | ✅ |
| `endMargin` | float | 終了マージン（RTL対応） | - | ✅ | ✅ |
| `horizontalMargin` | float | 水平マージン | - | ✅ | ✅ |
| `verticalMargin` | float | 垂直マージン | - | ✅ | ✅ |
| `paddings` | array/float | 全辺のパディング | - | ✅ | ✅ |
| `padding` | array/float | パディングの代替構文 | - | ✅ | ✅ |
| `paddingLeft` | float | 左パディング | - | ✅ | ✅ |
| `paddingRight` | float | 右パディング | - | ✅ | ✅ |
| `paddingTop` | float | 上パディング | - | ✅ | ✅ |
| `paddingBottom` | float | 下パディング | - | ✅ | ✅ |
| `paddingStart` | float | 開始パディング（RTL対応） | - | ✅ | ✅ |
| `paddingEnd` | float | 終了パディング（RTL対応） | - | ✅ | ✅ |
| `horizontalPadding` | float | 水平パディング | - | ✅ | ✅ |
| `verticalPadding` | float | 垂直パディング | - | ✅ | ✅ |

### 配置と位置決め

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `gravity` | string | グラビティ配置 | - | - | ✅ |
| `layout_gravity` | string | レイアウトグラビティ | - | - | ✅ |
| `alignment` | string | Compose配置 | - | ✅ | - |
| `contentAlignment` | string | コンテンツ配置 | - | ✅ | - |
| `horizontalAlignment` | string | 水平配置 | - | ✅ | - |
| `verticalArrangement` | string | 垂直配列 | - | ✅ | - |
| `centerInParent` | boolean | 水平および垂直の両方で中央配置 | false | ✅ | ✅ |
| `centerVertical` | boolean | 親の垂直中央に配置 | false | ✅ | ✅ |
| `centerHorizontal` | boolean | 親の水平中央に配置 | false | ✅ | ✅ |
| `alignTop` | boolean | 親の上端に配置 | false | ✅ | ✅ |
| `alignBottom` | boolean | 親の下端に配置 | false | ✅ | ✅ |
| `alignLeft` | boolean | 親の左端に配置 | false | ✅ | ✅ |
| `alignRight` | boolean | 親の右端に配置 | false | ✅ | ✅ |
| `alignStart` | boolean | 親の開始端に配置 | false | ✅ | ✅ |
| `alignEnd` | boolean | 親の終了端に配置 | false | ✅ | ✅ |

### 視覚的外観

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `background` | string | 背景色（16進数またはカラー名） | - | ✅ | ✅ |
| `backgroundColor` | string | 背景色の代替 | - | ✅ | ✅ |
| `backgroundGradient` | array | グラデーション色 | - | ✅ | ✅ |
| `gradientAngle` | float | グラデーション角度 | 0 | ✅ | ✅ |
| `cornerRadius` | float/array | 角の丸み（全体または[左上、右上、右下、左下]） | - | ✅ | ✅ |
| `borderWidth` | float | 境界線の幅 | - | ✅ | ✅ |
| `borderColor` | string | 境界線の色 | - | ✅ | ✅ |
| `shadow` | boolean/object | シャドウ設定 | - | ✅ | ✅ |
| `shadowRadius` | float | シャドウブラー半径 | 4 | ✅ | ✅ |
| `shadowOffset` | array | シャドウオフセット [x, y] | [0, 2] | ✅ | ✅ |
| `shadowColor` | string | シャドウ色 | "#000000" | ✅ | ✅ |
| `shadowOpacity` | float | シャドウ不透明度（0-1） | 0.25 | ✅ | ✅ |
| `elevation` | float | シャドウ用エレベーション | - | ✅ | ✅ |
| `alpha` | float | ビュー不透明度（0-1） | 1 | ✅ | ✅ |
| `opacity` | float | 不透明度の代替 | 1 | ✅ | ✅ |
| `hidden` | boolean/string | ビューを隠す | false | ✅ | ✅ |
| `visibility` | string | 可視状態（"visible"、"invisible"、"gone"） | "visible" | ✅ | ✅ |
| `clip` | boolean | コンテンツを境界にクリップ | false | ✅ | ✅ |
| `clipToBounds` | boolean | クリップの代替 | false | ✅ | ✅ |

### インタラクション

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `onclick` | string | クリックハンドラメソッド名 | - | ✅ | ✅ |
| `onLongClick` | string | ロングクリックハンドラ | - | ✅ | ✅ |
| `onDoubleClick` | string | ダブルクリックハンドラ | - | ✅ | ✅ |
| `enabled` | boolean/string | ビューの有効/無効 | true | ✅ | ✅ |
| `clickable` | boolean | ビューをクリック可能にする | - | ✅ | ✅ |
| `focusable` | boolean | ビューをフォーカス可能にする | - | ✅ | ✅ |
| `selectable` | boolean | ビューを選択可能にする | - | ✅ | ✅ |
| `ripple` | boolean | クリック時にリップルエフェクトを表示 | true | ✅ | ✅ |
| `tapBackground` | string | タップ時の背景色 | - | ✅ | ✅ |

### 変形

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `rotation` | float | 度数での回転 | 0 | ✅ | ✅ |
| `rotationX` | float | X軸回転 | 0 | ✅ | ✅ |
| `rotationY` | float | Y軸回転 | 0 | ✅ | ✅ |
| `scale` | float | 均等スケール | 1 | ✅ | ✅ |
| `scaleX` | float | X軸スケール | 1 | ✅ | ✅ |
| `scaleY` | float | Y軸スケール | 1 | ✅ | ✅ |
| `translationX` | float | X平行移動 | 0 | ✅ | ✅ |
| `translationY` | float | Y平行移動 | 0 | ✅ | ✅ |
| `translationZ` | float | Z平行移動 | 0 | ✅ | ✅ |

## コンポーネント固有属性

### Label（Text）

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `text` | string | 表示テキスト | - | ✅ | ✅ |
| `fontSize` | float | テキストサイズ（sp単位） | 14 | ✅ | ✅ |
| `fontColor` | string | テキスト色 | "#000000" | ✅ | ✅ |
| `fontWeight` | string | フォントウェイト（"normal"、"bold"、"light"など） | "normal" | ✅ | ✅ |
| `fontStyle` | string | フォントスタイル（"normal"、"italic"） | "normal" | ✅ | ✅ |
| `fontFamily` | string | フォントファミリー名 | - | ✅ | ✅ |
| `textAlign` | string | テキスト配置（"left"、"center"、"right"、"justify"） | "left" | ✅ | ✅ |
| `lineHeight` | float | 行の高さ乗数 | - | ✅ | ✅ |
| `letterSpacing` | float | 文字間隔 | - | ✅ | ✅ |
| `maxLines` | integer | 最大行数 | - | ✅ | ✅ |
| `minLines` | integer | 最小行数 | - | ✅ | ✅ |
| `ellipsize` | string | テキスト省略（"start"、"middle"、"end"） | "end" | ✅ | ✅ |
| `underline` | boolean | 下線 | false | ✅ | ✅ |
| `strikethrough` | boolean | 取り消し線 | false | ✅ | ✅ |
| `lineBreakMode` | string | 改行モード | "wordWrap" | ✅ | ✅ |
| `textDecoration` | string | テキスト装飾スタイル | - | ✅ | ✅ |
| `includeFontPadding` | boolean | フォントパディングを含む | true | - | ✅ |
| `textAllCaps` | boolean | 大文字に変換 | false | - | ✅ |

### Button

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `text` | string | ボタンラベル | - | ✅ | ✅ |
| `onclick` | string | クリックハンドラ | - | ✅ | ✅ |
| `enabled` | boolean/string | 有効状態 | true | ✅ | ✅ |
| `loading` | boolean | ローディング状態を表示 | false | ✅ | ✅ |
| `icon` | string | アイコンリソース | - | ✅ | ✅ |
| `iconPosition` | string | アイコン位置（"start"、"end"） | "start" | ✅ | ✅ |
| `style` | string | ボタンスタイル | - | ✅ | ✅ |

### TextField

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `text` | string | 入力値（バインド可能） | - | ✅ | ✅ |
| `hint` | string | プレースホルダーテキスト | - | ✅ | ✅ |
| `label` | string | フローティングラベル | - | ✅ | - |
| `helperText` | string | フィールド下のヘルパーテキスト | - | ✅ | ✅ |
| `errorText` | string | エラーメッセージ | - | ✅ | ✅ |
| `onTextChange` | string | テキスト変更ハンドラ | - | ✅ | ✅ |
| `onFocusChange` | string | フォーカス変更ハンドラ | - | ✅ | ✅ |
| `secure` | boolean | パスワード入力 | false | ✅ | ✅ |
| `maxLength` | integer | 最大文字数 | - | ✅ | ✅ |
| `minLength` | integer | 最小文字数 | - | ✅ | ✅ |
| `keyboardType` | string | キーボードタイプ | "text" | ✅ | ✅ |
| `imeAction` | string | IMEアクションボタン | "done" | ✅ | ✅ |
| `readOnly` | boolean | 読み取り専用状態 | false | ✅ | ✅ |
| `singleLine` | boolean | 単一行入力 | true | ✅ | ✅ |
| `maxLines` | integer | 最大行数 | 1 | ✅ | ✅ |
| `leadingIcon` | string | 先頭アイコン | - | ✅ | - |
| `trailingIcon` | string | 末尾アイコン | - | ✅ | - |

### Image

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `src` | string | ローカルリソース名 | - | ✅ | ✅ |
| `url` | string | ネットワークURL | - | ✅ | ✅ |
| `placeholder` | string | プレースホルダーリソース | - | ✅ | ✅ |
| `errorImage` | string | エラー状態画像 | - | ✅ | ✅ |
| `contentMode` | string | スケールタイプ | "fit" | ✅ | ✅ |
| `contentDescription` | string | アクセシビリティ説明 | - | ✅ | ✅ |
| `tint` | string | 画像ティント色 | - | ✅ | ✅ |
| `size` | float | 正方形サイズ | - | ✅ | ✅ |
| `circle` | boolean | 円形クロップ | false | ✅ | ✅ |
| `blur` | float | ブラー半径 | - | ✅ | ✅ |

### Switch

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `checked` | boolean/string | チェック状態（バインド可能） | false | ✅ | ✅ |
| `onCheckedChange` | string | 状態変更ハンドラ | - | ✅ | ✅ |
| `enabled` | boolean | 有効状態 | true | ✅ | ✅ |
| `thumbColor` | string | つまみ色 | - | ✅ | ✅ |
| `trackColor` | string | トラック色 | - | ✅ | ✅ |

### CheckBox

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `checked` | boolean/string | チェック状態（バインド可能） | false | ✅ | ✅ |
| `onCheckedChange` | string | 状態変更ハンドラ | - | ✅ | ✅ |
| `text` | string | ラベルテキスト | - | ✅ | ✅ |
| `enabled` | boolean | 有効状態 | true | ✅ | ✅ |
| `checkColor` | string | チェックマーク色 | - | ✅ | ✅ |

### RadioButton

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `selected` | boolean/string | 選択状態 | false | ✅ | ✅ |
| `onSelect` | string | 選択ハンドラ | - | ✅ | ✅ |
| `value` | string | ラジオ値 | - | ✅ | ✅ |
| `group` | string | ラジオグループ名 | - | ✅ | ✅ |
| `text` | string | ラベルテキスト | - | ✅ | ✅ |

### Slider

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `value` | float/string | 現在値（バインド可能） | 0 | ✅ | ✅ |
| `onValueChange` | string | 値変更ハンドラ | - | ✅ | ✅ |
| `min` | float | 最小値 | 0 | ✅ | ✅ |
| `max` | float | 最大値 | 100 | ✅ | ✅ |
| `step` | float | ステップ増分 | 1 | ✅ | ✅ |
| `enabled` | boolean | 有効状態 | true | ✅ | ✅ |
| `thumbColor` | string | つまみ色 | - | ✅ | ✅ |
| `activeTrackColor` | string | アクティブトラック色 | - | ✅ | ✅ |
| `inactiveTrackColor` | string | 非アクティブトラック色 | - | ✅ | ✅ |

### ProgressBar

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `progress` | float/string | 進捗値（0-1） | 0 | ✅ | ✅ |
| `indeterminate` | boolean | 不定状態 | false | ✅ | ✅ |
| `progressColor` | string | 進捗色 | - | ✅ | ✅ |
| `backgroundColor` | string | トラック背景色 | - | ✅ | ✅ |
| `circular` | boolean | 円形進捗 | false | ✅ | ✅ |

### ScrollView

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `scrollDirection` | string | スクロール方向（"vertical"、"horizontal"） | "vertical" | ✅ | ✅ |
| `showScrollbar` | boolean | スクロールバーを表示 | true | ✅ | ✅ |
| `scrollbarThickness` | float | スクロールバーの太さ | - | ✅ | - |
| `fillViewport` | boolean | ビューポートを埋める | false | - | ✅ |
| `nestedScrollingEnabled` | boolean | ネストスクロール | true | ✅ | ✅ |

### コンテナビュー

#### View（LinearLayout/Column/Row）

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `orientation` | string | レイアウト方向（"vertical"、"horizontal"） | "vertical" | ✅ | ✅ |
| `arrangement` | string | 子の配列（Compose） | - | ✅ | - |
| `alignment` | string | 子の配置 | - | ✅ | - |
| `spacing` | float | 子間のスペース | 0 | ✅ | - |
| `divider` | boolean/object | 区切り線を表示 | false | - | ✅ |

#### HStack（Row）

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `horizontalArrangement` | string | 水平配列 | "Start" | ✅ | - |
| `verticalAlignment` | string | 垂直配置 | "Top" | ✅ | - |
| `spacing` | float | アイテム間スペース | 0 | ✅ | - |

#### VStack（Column）

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `verticalArrangement` | string | 垂直配列 | "Top" | ✅ | - |
| `horizontalAlignment` | string | 水平配置 | "Start" | ✅ | - |
| `spacing` | float | アイテム間スペース | 0 | ✅ | - |

#### ZStack（Box/FrameLayout）

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `contentAlignment` | string | コンテンツ配置 | "TopStart" | ✅ | - |

### Collection

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `bind` | string | データバインディング式 | - | ✅ | ✅ |
| `columns` | integer | 列数 | 1 | ✅ | ✅ |
| `scrollDirection` | string | スクロール方向 | "vertical" | ✅ | ✅ |
| `cell` | object | セルテンプレート | - | ✅ | ✅ |
| `spacing` | float | アイテム間隔 | 0 | ✅ | ✅ |
| `contentPadding` | array/float | コンテンツパディング | - | ✅ | ✅ |
| `showScrollIndicator` | boolean | スクロールインジケーターを表示 | true | ✅ | ✅ |

### WebView

| 属性 | 型 | 説明 | デフォルト | Compose | XML |
|:----------|:-----|:------------|:--------|:--------|:----|
| `url` | string | WebURL | - | ✅ | ✅ |
| `html` | string | HTMLコンテンツ | - | ✅ | ✅ |
| `javaScriptEnabled` | boolean | JavaScriptを有効にする | true | ✅ | ✅ |
| `onPageFinished` | string | ページ読み込みハンドラ | - | ✅ | ✅ |
| `userAgent` | string | ユーザーエージェント文字列 | - | ✅ | ✅ |

## データバインディング式

### バインディング構文

KotlinJsonUIは様々なデータバインディング式をサポートします：

| 構文 | 説明 | 例 |
|:-------|:------------|:--------|
| `@{property}` | シンプルプロパティバインディング | `@{userName}` |
| `@{object.property}` | ネストされたプロパティ | `@{user.name}` |
| `@{condition ? true : false}` | 三項演算子 | `@{isLoggedIn ? 'visible' : 'gone'}` |
| `@{!property}` | 否定 | `@{!isLoading}` |
| `@{property1 && property2}` | 論理AND | `@{isValid && isEnabled}` |
| `@{property1 \|\| property2}` | 論理OR | `@{hasError \|\| isEmpty}` |
| `@{property == value}` | 等価 | `@{status == 'active'}` |
| `@{property != value}` | 不等価 | `@{count != 0}` |
| `@{property > value}` | より大きい | `@{score > 100}` |
| `@{property >= value}` | 以上 | `@{age >= 18}` |
| `@{property < value}` | より小さい | `@{remaining < 10}` |
| `@{property <= value}` | 以下 | `@{progress <= 1.0}` |
| `@{property + value}` | 加算 | `@{count + 1}` |
| `@{property - value}` | 減算 | `@{total - discount}` |
| `@{property * value}` | 乗算 | `@{price * quantity}` |
| `@{property / value}` | 除算 | `@{total / count}` |
| `@[arrayProperty]` | 配列バインディング | `@[items]` |

## プラットフォーム固有注記

### Jetpack Compose固有

- Composeはスタイリングに`Modifier`システムを使用
- `@Composable`ラムダ式をサポート
- より良いアニメーションサポート
- より柔軟なレイアウトシステム

### Android Views固有

- 従来のView階層を使用
- XML属性を直接サポート
- より良い後方互換性
- より成熟したエコシステム

## スタイルファイル

スタイルは別のJSONファイルで定義して参照できます：

```json
// styles/primary_button.json
{
  "background": "#007AFF",
  "fontColor": "#FFFFFF",
  "cornerRadius": 8,
  "padding": [12, 24],
  "fontSize": 16,
  "fontWeight": "bold"
}
```

レイアウトでの使用：
```json
{
  "type": "Button",
  "style": "primary_button",
  "text": "Click Me"
}
```

## インクルードシステム

変数置換で外部JSONファイルをインクルード：

```json
{
  "include": "header",
  "variables": {
    "title": "Welcome",
    "subtitle": "@{user.name}"
  }
}
```

## 関連項目

- [[Component-Reference]] - 詳細なコンポーネントドキュメント
- [[Data-Binding]] - 完全なデータバインディングガイド
- [[CLI-Commands]] - CLIツールリファレンス
- [[Migration-Guide]] - プラットフォーム移行ガイド