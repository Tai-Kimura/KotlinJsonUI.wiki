**English** | [日本語](All-Attributes-ja.md)

# All Attributes - KotlinJsonUI Complete Reference

This document provides a comprehensive reference of all attributes available in KotlinJsonUI framework, organized by category and component type.

## Table of Contents
- [Common Attributes](#common-attributes)
- [Component-Specific Attributes](#component-specific-attributes)
- [Platform-Specific Notes](#platform-specific-notes)

## Platform Support Legend
- **Compose**: ✅ Supported in Jetpack Compose mode
- **XML**: ✅ Supported in Android Views (XML) mode
- **Binding**: ✅ Supports `@{propertyName}` data binding

## Common Attributes

These attributes are available to most/all components in KotlinJsonUI.

### Core Identification & Structure

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `id` | string | Unique identifier for the view | ✅ | ✅ | - |
| `type` | string | View type name (required) | ✅ | ✅ | - |
| `generatedBy` | string | AI generation command metadata (not rendered) | ✅ | ✅ | - |
| `include` | string | Include another JSON layout (filename without extension) | ✅ | ✅ | - |
| `style` | string | Style file name (without extension) | ✅ | ✅ | - |
| `propertyName` | string | Property name for binding | ✅ | ✅ | - |
| `binding_id` | string | Binding ID | ✅ | ✅ | - |
| `binding_group` | string/array | Groups related bindings for batch updates | ✅ | ✅ | - |
| `data` | array | Data model definitions for binding | ✅ | ✅ | - |
| `child` | array | Child component(s) | ✅ | ✅ | - |
| `children` | array | Child components (alias for child) | ✅ | ✅ | - |
| `variables` | object | Variables for dynamic content | ✅ | ✅ | - |
| `shared_data` | object | Data passed to included components | ✅ | ✅ | - |

### Layout & Positioning

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `width` | number/string | Width ("matchParent", "wrapContent", or number) - required unless weight specified | ✅ | ✅ | ✅ |
| `height` | number/string | Height ("matchParent", "wrapContent", or number) - required unless weight specified | ✅ | ✅ | ✅ |
| `minWidth` | number | Minimum width | ✅ | ✅ | ✅ |
| `maxWidth` | number | Maximum width | ✅ | ✅ | ✅ |
| `minHeight` | number | Minimum height | ✅ | ✅ | ✅ |
| `maxHeight` | number | Maximum height | ✅ | ✅ | ✅ |
| `widthWeight` | number | Width weight for flexible layouts | ✅ | ✅ | ✅ |
| `heightWeight` | number | Height weight for flexible layouts | ✅ | ✅ | ✅ |
| `maxWidthWeight` | number | Maximum width weight | ✅ | ✅ | ✅ |
| `maxHeightWeight` | number | Maximum height weight | ✅ | ✅ | ✅ |
| `minWidthWeight` | number | Minimum width weight | ✅ | ✅ | ✅ |
| `minHeightWeight` | number | Minimum height weight | ✅ | ✅ | ✅ |
| `aspectWidth` | number | Aspect ratio width | ✅ | ✅ | ✅ |
| `aspectHeight` | number | Aspect ratio height | ✅ | ✅ | ✅ |
| `weight` | number/string | Shorthand for widthWeight | ✅ | ✅ | ✅ |
| `fillMaxSize` | boolean | Fill available space | ✅ | - | - |
| `fillMaxWidth` | boolean | Fill available width | ✅ | - | - |
| `fillMaxHeight` | boolean | Fill available height | ✅ | - | - |
| `indexBelow` | string | Place below specified view ID | ✅ | ✅ | - |
| `indexAbove` | string | Place above specified view ID | ✅ | ✅ | - |

### Margins & Padding

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `margins` | number/array | Margin as single value or [top, right, bottom, left] | ✅ | ✅ | - |
| `margin` | number/array | Alternative margin syntax | ✅ | ✅ | - |
| `topMargin` | number | Top margin | ✅ | ✅ | ✅ |
| `bottomMargin` | number | Bottom margin | ✅ | ✅ | ✅ |
| `leftMargin` | number | Left margin | ✅ | ✅ | ✅ |
| `rightMargin` | number | Right margin | ✅ | ✅ | ✅ |
| `startMargin` | number | Start margin (RTL aware) | ✅ | ✅ | ✅ |
| `endMargin` | number | End margin (RTL aware) | ✅ | ✅ | ✅ |
| `horizontalMargin` | number | Horizontal margin | ✅ | ✅ | ✅ |
| `verticalMargin` | number | Vertical margin | ✅ | ✅ | ✅ |
| `paddings` | number/array | Padding as single value or [top, right, bottom, left] | ✅ | ✅ | - |
| `padding` | number/array | Alternative padding syntax | ✅ | ✅ | - |
| `paddingTop` | number | Top padding | ✅ | ✅ | ✅ |
| `paddingBottom` | number | Bottom padding | ✅ | ✅ | ✅ |
| `paddingLeft` | number | Left padding | ✅ | ✅ | ✅ |
| `paddingRight` | number | Right padding | ✅ | ✅ | ✅ |
| `paddingStart` | number | Start padding (RTL aware) | ✅ | ✅ | ✅ |
| `paddingEnd` | number | End padding (RTL aware) | ✅ | ✅ | ✅ |
| `horizontalPadding` | number | Horizontal padding | ✅ | ✅ | ✅ |
| `verticalPadding` | number | Vertical padding | ✅ | ✅ | ✅ |
| `rightPadding` | number | Right padding (alias) | ✅ | ✅ | ✅ |
| `leftPadding` | number | Left padding (alias) | ✅ | ✅ | ✅ |

### Alignment & Positioning

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `centerInParent` | boolean | Center both horizontally and vertically | ✅ | ✅ | ✅ |
| `centerVertical` | boolean | Center vertically in parent | ✅ | ✅ | ✅ |
| `centerHorizontal` | boolean | Center horizontally in parent | ✅ | ✅ | ✅ |
| `alignTop` | boolean | Align to parent top | ✅ | ✅ | ✅ |
| `alignBottom` | boolean | Align to parent bottom | ✅ | ✅ | ✅ |
| `alignLeft` | boolean | Align to parent left | ✅ | ✅ | ✅ |
| `alignRight` | boolean | Align to parent right | ✅ | ✅ | ✅ |
| `alignStart` | boolean | Align to parent start | ✅ | ✅ | ✅ |
| `alignEnd` | boolean | Align to parent end | ✅ | ✅ | ✅ |
| `alignTopOfView` | string | Align below specified view ID | ✅ | ✅ | - |
| `alignBottomOfView` | string | Align above specified view ID | ✅ | ✅ | - |
| `alignLeftOfView` | string | Align to right of specified view ID | ✅ | ✅ | - |
| `alignRightOfView` | string | Align to left of specified view ID | ✅ | ✅ | - |
| `alignTopView` | string | Align top edge with specified view | ✅ | ✅ | - |
| `alignBottomView` | string | Align bottom edge with specified view | ✅ | ✅ | - |
| `alignLeftView` | string | Align left edge with specified view | ✅ | ✅ | - |
| `alignRightView` | string | Align right edge with specified view | ✅ | ✅ | - |
| `alignCenterVerticalView` | string | Align vertical center with specified view | ✅ | ✅ | - |
| `alignCenterHorizontalView` | string | Align horizontal center with specified view | ✅ | ✅ | - |
| `gravity` | string | Gravity alignment | - | ✅ | - |
| `layout_gravity` | string | Layout gravity | - | ✅ | - |
| `alignment` | string | Compose alignment | ✅ | - | - |
| `contentAlignment` | string | Content alignment | ✅ | - | - |
| `horizontalAlignment` | string | Horizontal alignment | ✅ | - | - |
| `verticalArrangement` | string | Vertical arrangement | ✅ | - | - |

### Visual Appearance

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `background` | string | Background color - hex (#RRGGBB/#RRGGBBAA) or color name | ✅ | ✅ | ✅ |
| `backgroundColor` | string | Alternative background color | ✅ | ✅ | ✅ |
| `backgroundGradient` | array | Gradient colors | ✅ | ✅ | - |
| `gradientAngle` | number | Gradient angle in degrees | ✅ | ✅ | - |
| `tapBackground` | string | Background color when tapped | ✅ | ✅ | ✅ |
| `highlightBackground` | string | Background color when highlighted | ✅ | ✅ | ✅ |
| `disabledBackground` | string | Background when disabled | ✅ | ✅ | ✅ |
| `cornerRadius` | number/array | Corner radius (all or [tl, tr, br, bl]) | ✅ | ✅ | ✅ |
| `borderWidth` | number | Border width | ✅ | ✅ | ✅ |
| `borderColor` | string | Border color - hex or color name | ✅ | ✅ | ✅ |
| `borderStyle` | string | Border line style: "solid", "dashed", "dotted" | ✅ | ✅ | - |
| `alpha` | number | Opacity (0-1) | ✅ | ✅ | ✅ |
| `opacity` | number | Alternative opacity | ✅ | ✅ | ✅ |
| `shadow` | boolean/object | Shadow configuration | ✅ | ✅ | - |
| `shadowRadius` | number | Shadow blur radius | ✅ | ✅ | - |
| `shadowOffset` | array | Shadow offset [x, y] | ✅ | ✅ | - |
| `shadowColor` | string | Shadow color | ✅ | ✅ | - |
| `shadowOpacity` | number | Shadow opacity (0-1) | ✅ | ✅ | - |
| `elevation` | number | Elevation for shadow | ✅ | ✅ | - |
| `clipToBounds` | boolean | Clip content to bounds | ✅ | ✅ | ✅ |
| `clip` | boolean | Clip content to bounds (alias) | ✅ | ✅ | ✅ |
| `tintColor` | string | Tint color | ✅ | ✅ | ✅ |

### Transform

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `rotation` | number | Rotation in degrees | ✅ | ✅ | - |
| `rotationX` | number | X-axis rotation | ✅ | ✅ | - |
| `rotationY` | number | Y-axis rotation | ✅ | ✅ | - |
| `scale` | number | Uniform scale | ✅ | ✅ | - |
| `scaleX` | number | X-axis scale | ✅ | ✅ | - |
| `scaleY` | number | Y-axis scale | ✅ | ✅ | - |
| `translationX` | number | X translation | ✅ | ✅ | - |
| `translationY` | number | Y translation | ✅ | ✅ | - |
| `translationZ` | number | Z translation | ✅ | ✅ | - |

### Interaction & Behavior

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `visibility` | string | "visible", "invisible", "gone" | ✅ | ✅ | ✅ |
| `hidden` | boolean | Whether component is hidden | ✅ | ✅ | ✅ |
| `enabled` | boolean | Whether component is enabled | ✅ | ✅ | ✅ |
| `userInteractionEnabled` | boolean | Enable user interaction | ✅ | ✅ | ✅ |
| `canTap` | boolean | Whether component is tappable | ✅ | ✅ | ✅ |
| `onClick` | binding | Click handler - binding only (@{functionName}) | ✅ | ✅ | ✅ |
| `onclick` | string | Click handler method name | ✅ | ✅ | - |
| `onLongClick` | binding | Long click handler | ✅ | ✅ | ✅ |
| `onLongPress` | binding | Long press gesture handler | ✅ | ✅ | ✅ |
| `onDoubleClick` | string | Double click handler | ✅ | ✅ | - |
| `onPan` | binding | Pan gesture handler | ✅ | ✅ | ✅ |
| `onPinch` | binding | Pinch gesture handler | ✅ | ✅ | ✅ |
| `onAppear` | string | Lifecycle callback when view appears | ✅ | ✅ | - |
| `onDisappear` | string | Lifecycle callback when view disappears | ✅ | ✅ | - |
| `clickable` | boolean | Make view clickable | ✅ | ✅ | - |
| `focusable` | boolean | Make view focusable | ✅ | ✅ | - |
| `selectable` | boolean | Make view selectable | ✅ | ✅ | - |
| `ripple` | boolean | Show ripple effect on click | ✅ | ✅ | - |

### Data Binding

| Attribute | Type | Description | Compose | XML |
|:----------|:-----|:------------|:-------:|:---:|
| `binding` | string/object | Data binding expression | ✅ | ✅ |
| `bind` | string/object | Data binding expression (alias) | ✅ | ✅ |

---

## Component-Specific Attributes

### View (LinearLayout/Column/Row)

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `orientation` | string | Layout orientation: "vertical", "horizontal" | ✅ | ✅ | - |
| `direction` | string | Layout direction: "topToBottom", "bottomToTop", "leftToRight", "rightToLeft", "none" | ✅ | ✅ | - |
| `alignment` | string | Child alignment | ✅ | - | - |
| `arrangement` | string | Child arrangement (Compose) | ✅ | - | - |
| `distribution` | string | Child distribution: "fill", "fillEqually", "equalSpacing", "equalCentering" | ✅ | - | - |
| `spacing` | number | Spacing between children | ✅ | - | ✅ |
| `divider` | boolean/object | Show dividers | - | ✅ | - |
| `highlighted` | boolean | View highlighted state | ✅ | ✅ | - |
| `gradient` | array | Gradient colors | ✅ | ✅ | - |
| `gradientDirection` | string | Gradient direction | ✅ | ✅ | - |
| `locations` | array | Gradient color stop locations | ✅ | ✅ | - |

### HStack (Row)

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `horizontalArrangement` | string | Horizontal arrangement | ✅ | - | - |
| `verticalAlignment` | string | Vertical alignment | ✅ | - | - |
| `spacing` | number | Spacing between items | ✅ | - | ✅ |

### VStack (Column)

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `verticalArrangement` | string | Vertical arrangement | ✅ | - | - |
| `horizontalAlignment` | string | Horizontal alignment | ✅ | - | - |
| `spacing` | number | Spacing between items | ✅ | - | ✅ |

### ZStack (Box/FrameLayout)

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `contentAlignment` | string | Content alignment | ✅ | - | - |

### Label (Text)

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `text` | string | Text content (supports interpolation) | ✅ | ✅ | ✅ |
| `font` | string | Font name or 'bold' | ✅ | ✅ | ✅ |
| `fontSize` | number | Font size in sp | ✅ | ✅ | ✅ |
| `fontColor` | string | Font color - hex or color name | ✅ | ✅ | ✅ |
| `fontWeight` | string | Font weight: "normal", "bold", "light", etc. | ✅ | ✅ | - |
| `fontStyle` | string | Font style: "normal", "italic" | ✅ | ✅ | - |
| `fontFamily` | string | Font family name | ✅ | ✅ | - |
| `textAlign` | string | Text alignment: "Left", "Center", "Right", "Justify" | ✅ | ✅ | ✅ |
| `lines` | number | Maximum number of lines (0 for unlimited) | ✅ | ✅ | ✅ |
| `maxLines` | number | Maximum line count | ✅ | ✅ | ✅ |
| `minLines` | number | Minimum line count | ✅ | ✅ | - |
| `lineBreakMode` | string | Truncation: "Char", "Clip", "Word", "Head", "Middle", "Tail" | ✅ | ✅ | - |
| `ellipsize` | string | Text truncation: "start", "middle", "end" | ✅ | ✅ | - |
| `lineHeight` | number | Line height multiplier | ✅ | ✅ | ✅ |
| `lineHeightMultiple` | number | Line height multiplier (alias) | ✅ | ✅ | ✅ |
| `lineSpacing` | number | Line spacing | ✅ | ✅ | ✅ |
| `letterSpacing` | number | Letter spacing | ✅ | ✅ | - |
| `edgeInset` | array/string | Edge insets | ✅ | ✅ | - |
| `underline` | boolean/object | Underline text | ✅ | ✅ | - |
| `strikethrough` | boolean/object | Strike through text | ✅ | ✅ | - |
| `textDecoration` | string | Text decoration style | ✅ | ✅ | - |
| `autoShrink` | boolean | Enable auto-shrink | ✅ | ✅ | - |
| `minimumScaleFactor` | number | Minimum scale factor for auto-shrink (0-1) | ✅ | ✅ | ✅ |
| `linkable` | boolean | Enable URL/phone detection | ✅ | ✅ | ✅ |
| `textShadow` | string/object | Text shadow configuration | ✅ | ✅ | - |
| `hint` | string | Placeholder text when empty | ✅ | ✅ | - |
| `placeholder` | string | Placeholder text (alias) | ✅ | ✅ | - |
| `hintColor` | string | Hint text color | ✅ | ✅ | ✅ |
| `highlightColor` | string | Font color when selected | ✅ | ✅ | ✅ |
| `highlightAttributes` | object | Highlight styling attributes | ✅ | ✅ | - |
| `hintAttributes` | object | Hint text styling attributes | ✅ | ✅ | - |
| `partialAttributes` | array | Partial text styling | ✅ | ✅ | - |
| `includeFontPadding` | boolean | Include font padding | - | ✅ | - |
| `textAllCaps` | boolean | Convert to uppercase | - | ✅ | - |

### Button

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `text` | string | Button text (supports interpolation) | ✅ | ✅ | ✅ |
| `font` | string | Font name or 'bold' | ✅ | ✅ | - |
| `fontSize` | number | Font size | ✅ | ✅ | - |
| `fontColor` | string | Font color - hex or color name | ✅ | ✅ | ✅ |
| `disabledFontColor` | string | Font color when disabled | ✅ | ✅ | ✅ |
| `highlightColor` | string | Highlight color | ✅ | ✅ | ✅ |
| `hilightColor` | string | Highlight color (typo alias) | ✅ | ✅ | - |
| `tapBackground` | string | Background when tapped | ✅ | ✅ | - |
| `highlightBackground` | string | Background when highlighted | ✅ | ✅ | - |
| `image` | string | Button image | ✅ | ✅ | - |
| `icon` | string | Icon resource | ✅ | ✅ | - |
| `iconPosition` | string | Icon position: "start", "end" | ✅ | ✅ | - |
| `textAlign` | string | Text alignment: "Left", "Center", "Right" | ✅ | ✅ | - |
| `loading` | boolean | Show loading state | ✅ | ✅ | - |

### Image

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `src` | string | Local resource name | ✅ | ✅ | ✅ |
| `srcName` | string | Image source name (alias) | ✅ | ✅ | ✅ |
| `highlightSrc` | string | Image when highlighted | ✅ | ✅ | ✅ |
| `contentMode` | string | Content mode: "fit", "fill", "center", "crop", "AspectFill", "AspectFit", etc. | ✅ | ✅ | ✅ |
| `contentDescription` | string | Accessibility description | ✅ | ✅ | - |
| `tint` | string | Image tint color | ✅ | ✅ | - |
| `size` | number | Square size | ✅ | ✅ | - |
| `renderingMode` | string | Rendering mode: "original", "template" | ✅ | ✅ | - |

### NetworkImage

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `src` | string | Image URL | ✅ | ✅ | ✅ |
| `url` | string | Image URL (alias) | ✅ | ✅ | ✅ |
| `hint` | string | Placeholder image name | ✅ | ✅ | - |
| `placeholder` | string | Placeholder resource | ✅ | ✅ | - |
| `defaultImage` | string | Default image name | ✅ | ✅ | - |
| `errorImage` | string | Error state image | ✅ | ✅ | - |
| `loadingImage` | string | Loading state image | ✅ | ✅ | - |
| `contentMode` | string | Content mode | ✅ | ✅ | ✅ |
| `circle` | boolean | Circular crop | ✅ | ✅ | - |
| `blur` | number | Blur radius | ✅ | ✅ | - |

### TextField

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `text` | string | Text content (two-way binding) | ✅ | ✅ | ✅ |
| `hint` | string | Placeholder text | ✅ | ✅ | - |
| `placeholder` | string | Placeholder text (alias) | ✅ | ✅ | - |
| `label` | string | Floating label | ✅ | - | - |
| `helperText` | string | Helper text below field | ✅ | ✅ | - |
| `errorText` | string | Error message | ✅ | ✅ | - |
| `hintColor` | string | Placeholder color | ✅ | ✅ | ✅ |
| `hintFont` | string | Placeholder font | ✅ | ✅ | - |
| `hintFontSize` | number | Placeholder font size | ✅ | ✅ | - |
| `hintAttributes` | object | Hint text attributes | ✅ | ✅ | - |
| `font` | string | Font name or 'bold' | ✅ | ✅ | ✅ |
| `fontSize` | number | Font size | ✅ | ✅ | ✅ |
| `fontColor` | string | Font color | ✅ | ✅ | ✅ |
| `textAlign` | string | Text alignment | ✅ | ✅ | - |
| `borderStyle` | string | Border style: "none", "line", "bezel", "roundedRect" | ✅ | ✅ | - |
| `input` | string | Input type: "default", "alphabet", "email", "number", "phone", "url", "password", "decimal" | ✅ | ✅ | - |
| `keyboardType` | string | Keyboard type | ✅ | ✅ | - |
| `imeAction` | string | IME action button | ✅ | ✅ | - |
| `returnKeyType` | string | Return key type | ✅ | ✅ | - |
| `contentType` | string | Content type for autofill | ✅ | ✅ | ✅ |
| `secure` | boolean | Secure text entry for passwords | ✅ | ✅ | ✅ |
| `readOnly` | boolean | Read-only state | ✅ | ✅ | - |
| `singleLine` | boolean | Single line input | ✅ | ✅ | - |
| `maxLength` | number | Maximum characters | ✅ | ✅ | - |
| `minLength` | number | Minimum characters | ✅ | ✅ | - |
| `maxLines` | number | Maximum lines | ✅ | ✅ | - |
| `fieldPadding` | number | Field padding | ✅ | ✅ | - |
| `textPaddingLeft` | number | Text padding left | ✅ | ✅ | - |
| `leadingIcon` | string | Leading icon | ✅ | - | - |
| `trailingIcon` | string | Trailing icon | ✅ | - | - |
| `onTextChange` | string | Text change handler | ✅ | ✅ | - |
| `onFocusChange` | string | Focus change handler | ✅ | ✅ | - |
| `onFocus` | string | Focus event handler | ✅ | ✅ | - |
| `onBlur` | string | Blur event handler | ✅ | ✅ | - |
| `onBeginEditing` | string | Begin editing event handler | ✅ | ✅ | - |
| `onEndEditing` | string | End editing event handler | ✅ | ✅ | - |

### TextView

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `text` | string | Text content (two-way binding) | ✅ | ✅ | ✅ |
| `hint` | string | Placeholder text | ✅ | ✅ | - |
| `placeholder` | string | Placeholder text (alias) | ✅ | ✅ | - |
| `hintColor` | string | Placeholder color | ✅ | ✅ | ✅ |
| `hintFont` | string | Placeholder font | ✅ | ✅ | - |
| `hintFontSize` | number | Placeholder font size | ✅ | ✅ | - |
| `hintLineHeightMultiple` | number | Placeholder line height multiplier | ✅ | ✅ | - |
| `hintAttributes` | object | Hint styling attributes | ✅ | ✅ | - |
| `hideOnFocused` | boolean | Hide placeholder when focused (default: true) | ✅ | ✅ | - |
| `font` | string | Font name or 'bold' | ✅ | ✅ | ✅ |
| `fontSize` | number | Font size | ✅ | ✅ | ✅ |
| `fontColor` | string | Font color | ✅ | ✅ | ✅ |
| `textAlign` | string | Text alignment | ✅ | ✅ | - |
| `containerInset` | number/array | Container inset | ✅ | ✅ | - |
| `flexible` | boolean | Enable flexible height | ✅ | ✅ | - |
| `input` | string | Input type | ✅ | ✅ | - |
| `returnKeyType` | string | Return key type | ✅ | ✅ | - |
| `editable` | boolean | Enable/disable editing | ✅ | ✅ | - |
| `scrollEnabled` | boolean | Enable/disable scrolling | ✅ | ✅ | - |
| `keyboardType` | string | Keyboard type | ✅ | ✅ | - |
| `onTextChange` | string | Text change event selector | ✅ | ✅ | - |

### Switch

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `isOn` | boolean | Switch state (two-way binding) | ✅ | ✅ | ✅ |
| `value` | boolean | Switch state alias | ✅ | ✅ | ✅ |
| `checked` | boolean/string | Checked state (bindable) | ✅ | ✅ | ✅ |
| `bind` | binding | Two-way binding @{variable} | ✅ | ✅ | ✅ |
| `enabled` | boolean | Whether enabled | ✅ | ✅ | ✅ |
| `tint` | string | Tint color | ✅ | ✅ | ✅ |
| `tintColor` | string | Tint color (alias) | ✅ | ✅ | - |
| `onTintColor` | string | Track color when on | ✅ | ✅ | - |
| `thumbColor` | string | Thumb color | ✅ | ✅ | - |
| `thumbTintColor` | string | Thumb tint color | ✅ | ✅ | ✅ |
| `trackColor` | string | Track color | ✅ | ✅ | - |
| `onToggle` | string | Toggle handler function | ✅ | ✅ | - |
| `onCheckedChange` | string | State change handler | ✅ | ✅ | - |
| `onValueChange` | binding | Value change handler | ✅ | ✅ | ✅ |
| `labelAttributes` | object | Label styling | ✅ | ✅ | - |

### CheckBox

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `label` | string | Checkbox label | ✅ | ✅ | ✅ |
| `text` | string | Label text (alias) | ✅ | ✅ | ✅ |
| `isOn` | boolean | Checked state (two-way binding) | ✅ | ✅ | ✅ |
| `checked` | boolean/string | Checked state (bindable) | ✅ | ✅ | ✅ |
| `bind` | binding | Two-way binding @{variable} | ✅ | ✅ | ✅ |
| `icon` | string | Icon name for unchecked state | ✅ | ✅ | - |
| `src` | string | Icon name (alias) | ✅ | ✅ | - |
| `selectedIcon` | string | Selected icon name | ✅ | ✅ | - |
| `onSrc` | string | Selected icon name (alias) | ✅ | ✅ | - |
| `value` | any | Associated value when checked | ✅ | ✅ | - |
| `enabled` | boolean | Enable state | ✅ | ✅ | ✅ |
| `font` | string | Font name | ✅ | ✅ | ✅ |
| `fontSize` | number | Font size | ✅ | ✅ | ✅ |
| `fontColor` | string | Text color | ✅ | ✅ | ✅ |
| `checkColor` | string | Check mark color | ✅ | ✅ | - |
| `spacing` | number | Space between icon and text | ✅ | ✅ | ✅ |
| `onCheckedChange` | string | State change handler | ✅ | ✅ | - |
| `onValueChange` | binding | Value change handler | ✅ | ✅ | ✅ |

### Radio (RadioButton)

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `label` | string | Radio label | ✅ | ✅ | ✅ |
| `text` | string | Label text (alias) | ✅ | ✅ | ✅ |
| `group` | string | Radio group name (required) | ✅ | ✅ | - |
| `icon` | string | Icon name for normal state | ✅ | ✅ | - |
| `selectedIcon` | string | Selected icon name | ✅ | ✅ | - |
| `selected_icon` | string | Selected icon name (underscore alias) | ✅ | ✅ | - |
| `selected` | boolean/string | Selected state | ✅ | ✅ | ✅ |
| `checked` | boolean | Initial checked state | ✅ | ✅ | ✅ |
| `value` | string | Radio value | ✅ | ✅ | - |
| `font` | string | Font name | ✅ | ✅ | ✅ |
| `fontSize` | number | Font size | ✅ | ✅ | ✅ |
| `fontColor` | string | Text color | ✅ | ✅ | ✅ |
| `spacing` | number | Space between icon and text | ✅ | ✅ | ✅ |
| `onSelect` | string | Selection handler | ✅ | ✅ | - |

### Segment

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `items` | array | Segment items (required) | ✅ | ✅ | - |
| `selectedIndex` | number | Initially selected index (two-way binding) | ✅ | ✅ | ✅ |
| `tintColor` | string | Tint color | ✅ | ✅ | - |
| `normalColor` | string | Normal state color | ✅ | ✅ | ✅ |
| `selectedColor` | string | Selected state color | ✅ | ✅ | ✅ |
| `valueChange` | string | Value change event | ✅ | ✅ | - |

### Slider

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `value` | number/string | Current value (bindable) | ✅ | ✅ | ✅ |
| `minValue` | number | Minimum value | ✅ | ✅ | ✅ |
| `minimum` | number | Minimum value (alias) | ✅ | ✅ | ✅ |
| `min` | number | Minimum value (alias) | ✅ | ✅ | ✅ |
| `maxValue` | number | Maximum value | ✅ | ✅ | ✅ |
| `maximum` | number | Maximum value (alias) | ✅ | ✅ | ✅ |
| `max` | number | Maximum value (alias) | ✅ | ✅ | ✅ |
| `step` | number | Step increment | ✅ | ✅ | - |
| `enabled` | boolean | Enable state | ✅ | ✅ | ✅ |
| `tintColor` | string | Tint color | ✅ | ✅ | - |
| `thumbColor` | string | Thumb color | ✅ | ✅ | - |
| `activeTrackColor` | string | Active track color | ✅ | ✅ | - |
| `inactiveTrackColor` | string | Inactive track color | ✅ | ✅ | - |
| `onValueChange` | binding | Value change handler | ✅ | ✅ | ✅ |

### Progress (ProgressBar)

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `progress` | number/string | Progress value (0-1) | ✅ | ✅ | ✅ |
| `indeterminate` | boolean | Indeterminate state | ✅ | ✅ | - |
| `tintColor` | string | Tint color | ✅ | ✅ | - |
| `progressColor` | string | Progress color | ✅ | ✅ | - |
| `progressTintColor` | string | Progress portion color | ✅ | ✅ | ✅ |
| `trackTintColor` | string | Track portion color | ✅ | ✅ | ✅ |
| `backgroundColor` | string | Track background color | ✅ | ✅ | - |
| `circular` | boolean | Circular progress | ✅ | ✅ | - |

### Indicator

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `indicatorStyle` | string | Indicator style: "medium", "large" | ✅ | ✅ | - |
| `color` | string | Indicator color | ✅ | ✅ | ✅ |
| `hidesWhenStopped` | boolean | Hide when stopped | ✅ | ✅ | - |

### SelectBox

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `prompt` | string | Prompt text | ✅ | ✅ | - |
| `hint` | string | Hint text (alias for prompt) | ✅ | ✅ | - |
| `placeholder` | string | Placeholder text (alias) | ✅ | ✅ | - |
| `hintColor` | string | Hint text color | ✅ | ✅ | ✅ |
| `items` | array | List of items for normal picker | ✅ | ✅ | ✅ |
| `selectItemType` | string | Select type: "Normal", "Date" | ✅ | ✅ | - |
| `selectedIndex` | number | Initial selected index (two-way binding) | ✅ | ✅ | ✅ |
| `selectedDate` | string | Initial selected date (yyyy-MM-dd) | ✅ | ✅ | ✅ |
| `datePickerMode` | string | Date picker mode: "date", "time", "datetime", "dateAndTime", "countDown" | ✅ | ✅ | - |
| `datePickerStyle` | string | Date picker style: "automatic", "wheel", "wheels", "compact", "graphical", "inline" | ✅ | ✅ | - |
| `dateStringFormat` | string | Date string format | ✅ | ✅ | - |
| `minimumDate` | string | Minimum date (yyyy-MM-dd) | ✅ | ✅ | ✅ |
| `maximumDate` | string | Maximum date (yyyy-MM-dd) | ✅ | ✅ | ✅ |
| `minuteInterval` | number | Minute interval | ✅ | ✅ | - |
| `font` | string | Font name | ✅ | ✅ | - |
| `fontSize` | number | Font size | ✅ | ✅ | - |
| `fontColor` | string | Font color | ✅ | ✅ | - |
| `labelAttributes` | object | Label styling attributes | ✅ | ✅ | - |
| `onValueChange` | binding | Value change handler | ✅ | ✅ | ✅ |

### ScrollView

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `child` | array | Child component(s) | ✅ | ✅ | - |
| `children` | array | Child components | ✅ | ✅ | - |
| `orientation` | string | Scroll orientation: "horizontal", "vertical" | ✅ | ✅ | - |
| `scrollDirection` | string | Scroll direction (alias) | ✅ | ✅ | - |
| `showsHorizontalScrollIndicator` | boolean | Show horizontal indicator | ✅ | ✅ | - |
| `showsVerticalScrollIndicator` | boolean | Show vertical indicator | ✅ | ✅ | - |
| `showScrollbar` | boolean | Show scrollbar | ✅ | ✅ | - |
| `scrollbarThickness` | number | Scrollbar thickness | ✅ | - | - |
| `paging` | boolean | Enable paging | ✅ | ✅ | - |
| `bounces` | boolean | Enable bounce effect | ✅ | ✅ | - |
| `scrollEnabled` | boolean | Enable scrolling | ✅ | ✅ | ✅ |
| `contentInsetAdjustmentBehavior` | string | Content inset adjustment | ✅ | ✅ | - |
| `maxZoom` | number | Maximum zoom scale | ✅ | ✅ | ✅ |
| `minZoom` | number | Minimum zoom scale | ✅ | ✅ | ✅ |
| `fillViewport` | boolean | Fill viewport | - | ✅ | - |
| `nestedScrollingEnabled` | boolean | Nested scrolling | ✅ | ✅ | - |
| `keyboardDismissMode` | string | Keyboard dismiss mode | ✅ | ✅ | - |
| `keyboardAvoidance` | boolean | Enable keyboard avoidance | ✅ | ✅ | - |

### Collection

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `bind` | string | Data binding expression | ✅ | ✅ | - |
| `cellClasses` | array | Cell class definitions | ✅ | ✅ | - |
| `headerClasses` | array | Header class definitions | ✅ | ✅ | - |
| `footerClasses` | array | Footer class definitions | ✅ | ✅ | - |
| `cell` | object | Cell template | ✅ | ✅ | - |
| `columns` | number | Number of columns | ✅ | ✅ | - |
| `columnSpacing` | number | Spacing between columns | ✅ | ✅ | - |
| `lineSpacing` | number | Spacing between rows | ✅ | ✅ | - |
| `spacing` | number | Item spacing | ✅ | ✅ | ✅ |
| `horizontalScroll` | boolean | Enable horizontal scroll | ✅ | ✅ | - |
| `scrollDirection` | string | Scroll direction | ✅ | ✅ | - |
| `layout` | string | Layout type: "vertical", "horizontal", "Flow" | ✅ | ✅ | - |
| `orientation` | string | Layout orientation (alias) | ✅ | ✅ | - |
| `insets` | array/string | Content insets | ✅ | ✅ | - |
| `insetHorizontal` | number | Horizontal inset | ✅ | ✅ | - |
| `insetVertical` | number | Vertical inset | ✅ | ✅ | - |
| `contentInsets` | array/string | Content insets | ✅ | ✅ | - |
| `contentPadding` | array/float | Content padding | ✅ | ✅ | - |
| `itemWeight` | number | Item sizing weight | ✅ | ✅ | - |
| `showsHorizontalScrollIndicator` | boolean | Show horizontal indicator | ✅ | ✅ | - |
| `showsVerticalScrollIndicator` | boolean | Show vertical indicator | ✅ | ✅ | - |
| `showScrollIndicator` | boolean | Show scroll indicator | ✅ | ✅ | - |
| `paging` | boolean | Enable paging | ✅ | ✅ | - |
| `sections` | array | Section-based configuration | ✅ | ✅ | - |
| `items` | array | Data source binding | ✅ | ✅ | ✅ |
| `keyboardAvoidance` | boolean | Enable keyboard avoidance | ✅ | ✅ | - |
| `setTargetAsDelegate` | boolean | Set target as delegate | ✅ | ✅ | - |
| `setTargetAsDataSource` | boolean | Set target as data source | ✅ | ✅ | - |

### TabView

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `selectedIndex` | number | Currently selected tab index (two-way binding) | ✅ | ✅ | ✅ |
| `tabs` | array | Array of tab configurations (required) | ✅ | ✅ | - |
| `tabs[].title` | string | Tab title text | ✅ | ✅ | - |
| `tabs[].icon` | string | Tab icon name (drawable for Android) | ✅ | ✅ | - |
| `tabs[].selectedIcon` | string | Icon when tab is selected (optional) | ✅ | ✅ | - |
| `tabs[].iconType` | string | Icon source type: "system", "resource" (default: "system") | ✅ | ✅ | - |
| `tabs[].badge` | string/number | Badge value | ✅ | ✅ | ✅ |
| `tabs[].view` | string | Layout file name for this tab (without extension) | ✅ | ✅ | - |
| `tintColor` | string | Selected tab tint color | ✅ | ✅ | ✅ |
| `unselectedColor` | string | Unselected tab color | ✅ | ✅ | ✅ |
| `tabBarBackground` | string | Tab bar background color | ✅ | ✅ | ✅ |
| `showLabels` | boolean | Whether to show tab labels (default: true) | ✅ | ✅ | - |
| `onTabChange` | binding | Tab change handler | ✅ | ✅ | ✅ |

### WebView

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `url` | string | Web URL | ✅ | ✅ | ✅ |
| `html` | string | HTML content | ✅ | ✅ | - |
| `javaScriptEnabled` | boolean | Enable JavaScript | ✅ | ✅ | - |
| `onPageFinished` | string | Page load handler | ✅ | ✅ | - |
| `userAgent` | string | User agent string | ✅ | ✅ | - |
| `allowsBackForwardNavigationGestures` | boolean | Enable swipe navigation | ✅ | ✅ | - |
| `allowsLinkPreview` | boolean | Enable link preview | ✅ | ✅ | - |

### GradientView

| Attribute | Type | Description | Compose | XML |
|:----------|:-----|:------------|:-------:|:---:|
| `gradient` | array | Gradient colors | ✅ | ✅ |
| `gradientDirection` | string | Gradient direction: "Vertical", "Horizontal", "Oblique" | ✅ | ✅ |
| `locations` | array | Color stop locations (0.0-1.0) | ✅ | ✅ |

### Blur

| Attribute | Type | Description | Compose | XML |
|:----------|:-----|:------------|:-------:|:---:|
| `effectStyle` | string | Blur effect style: "Light", "Dark", "ExtraLight" | ✅ | ✅ |

### IconLabel

| Attribute | Type | Description | Compose | XML | Binding |
|:----------|:-----|:------------|:-------:|:---:|:-------:|
| `text` | string | Label text | ✅ | ✅ | ✅ |
| `font` | string | Font name | ✅ | ✅ | - |
| `fontSize` | number | Font size | ✅ | ✅ | - |
| `fontColor` | string | Text color | ✅ | ✅ | - |
| `textShadow` | string | Text shadow | ✅ | ✅ | - |
| `selectedFontColor` | string | Selected text color | ✅ | ✅ | - |
| `icon_on` | string | Selected icon | ✅ | ✅ | - |
| `icon_off` | string | Normal icon | ✅ | ✅ | - |
| `iconPosition` | string | Icon position: "Left", "Right", "Top", "Bottom" | ✅ | ✅ | - |
| `iconMargin` | number | Icon-text spacing | ✅ | ✅ | - |

---

## Data Binding Expressions

### Binding Syntax

KotlinJsonUI supports various data binding expressions:

| Syntax | Description | Example |
|:-------|:------------|:--------|
| `@{property}` | Simple property binding | `@{userName}` |
| `@{object.property}` | Nested property | `@{user.name}` |
| `@{condition ? true : false}` | Ternary operator | `@{isLoggedIn ? 'visible' : 'gone'}` |
| `@{!property}` | Negation | `@{!isLoading}` |
| `@{property1 && property2}` | Logical AND | `@{isValid && isEnabled}` |
| `@{property1 \|\| property2}` | Logical OR | `@{hasError \|\| isEmpty}` |
| `@{property == value}` | Equality | `@{status == 'active'}` |
| `@{property != value}` | Inequality | `@{count != 0}` |
| `@{property > value}` | Greater than | `@{score > 100}` |
| `@{property >= value}` | Greater or equal | `@{age >= 18}` |
| `@{property < value}` | Less than | `@{remaining < 10}` |
| `@{property <= value}` | Less or equal | `@{progress <= 1.0}` |
| `@{property + value}` | Addition | `@{count + 1}` |
| `@{property - value}` | Subtraction | `@{total - discount}` |
| `@{property * value}` | Multiplication | `@{price * quantity}` |
| `@{property / value}` | Division | `@{total / count}` |
| `@[arrayProperty]` | Array binding | `@[items]` |

---

## Platform-Specific Notes

### Jetpack Compose Specific

- Compose uses `Modifier` system for styling
- Supports `@Composable` lambda expressions
- Better animation support
- More flexible layout system
- Uses `fillMaxWidth`, `fillMaxHeight`, `fillMaxSize` for sizing

### Android Views Specific

- Uses traditional View hierarchy
- Supports XML attributes directly
- Better backward compatibility
- More mature ecosystem
- Uses `gravity` and `layout_gravity` for alignment

---

## Style Files

Styles can be defined in separate JSON files and referenced:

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

Use in layouts:
```json
{
  "type": "Button",
  "style": "primary_button",
  "text": "Click Me"
}
```

## Include System

Include external JSON files with variable substitution:

```json
{
  "include": "header",
  "variables": {
    "title": "Welcome",
    "subtitle": "@{user.name}"
  }
}
```

## See Also

- [[Component-Reference]] - Detailed component documentation
- [[Data-Binding]] - Complete data binding guide
- [[CLI-Commands]] - CLI tools reference
- [[Migration-Guide]] - Platform migration guide
