**English** | [日本語](Component-Reference-ja.md)

# Component Reference

This document provides a comprehensive reference for all components supported by KotlinJsonUI in Jetpack Compose.

## Component Types

### Basic Components

#### Text (Label)
Maps JSON `Label` to Compose `Text`

**Attributes:**
| Attribute | Type | Description | Example |
|:----------|:-----|:------------|:--------|
| `text` | string | Display text | `"Hello World"` |
| `fontSize` | float | Text size in sp | `16` |
| `fontColor` | string | Text color (hex) | `"#333333"` |
| `fontWeight` | string | Font weight | `"bold"` |
| `textAlign` | string | Alignment | `"center"` |
| `maxLines` | int | Max line count | `2` |
| `underline` | boolean | Underline text | `true` |
| `strikethrough` | boolean | Strike through | `true` |

**Example:**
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
Interactive button component

**Attributes:**
| Attribute | Type | Description | Example |
|:----------|:-----|:------------|:--------|
| `text` | string | Button label | `"Click Me"` |
| `onclick` | string | Click handler | `"handleClick"` |
| `enabled` | boolean/string | Enable state | `"@{isEnabled}"` |
| `background` | string | Background color | `"#007AFF"` |
| `fontColor` | string | Text color | `"#FFFFFF"` |
| `fontSize` | float | Text size | `16` |
| `cornerRadius` | float | Corner radius | `8` |
| `padding` | float/array | Internal padding | `[8, 16]` |

**Example:**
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
Display images from resources or network

**Attributes:**
| Attribute | Type | Description | Example |
|:----------|:-----|:------------|:--------|
| `src` | string | Resource name | `"logo"` |
| `url` | string | Network URL | `"@{imageUrl}"` |
| `contentMode` | string | Scale type | `"aspectFit"` |
| `size` | float | Image size | `100` |
| `width` | float | Image width | `200` |
| `height` | float | Image height | `150` |
| `cornerRadius` | float | Corner radius | `12` |

**Example:**
```json
{
  "type": "Image",
  "src": "profile_pic",
  "size": 80,
  "cornerRadius": 40,
  "contentMode": "aspectFill"
}
```

### Input Components

#### TextField
Single-line text input

**Attributes:**
| Attribute | Type | Description | Example |
|:----------|:-----|:------------|:--------|
| `text` | string | Input value | `"@{username}"` |
| `hint` | string | Placeholder | `"Enter username"` |
| `onTextChange` | string | Change handler | `"updateUsername"` |
| `secure` | boolean | Password input | `true` |
| `maxLength` | int | Max characters | `50` |
| `keyboardType` | string | Keyboard type | `"email"` |
| `enabled` | boolean | Enable input | `true` |

**Example:**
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
Multi-line text input

**Attributes:**
| Attribute | Type | Description | Example |
|:----------|:-----|:------------|:--------|
| `text` | string | Input value | `"@{description}"` |
| `hint` | string | Placeholder | `"Enter description"` |
| `onTextChange` | string | Change handler | `"updateDescription"` |
| `maxLines` | int | Max line count | `5` |
| `minLines` | int | Min line count | `3` |
| `editable` | boolean | Enable editing | `true` |

**Example:**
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
Toggle switch component

**Attributes:**
| Attribute | Type | Description | Example |
|:----------|:-----|:------------|:--------|
| `isOn` | boolean/string | Switch state | `"@{isEnabled}"` |
| `onclick` | string | Toggle handler | `"toggleFeature"` |
| `tintColor` | string | Active color | `"#007AFF"` |
| `enabled` | boolean | Enable switch | `true` |

**Example:**
```json
{
  "type": "Switch",
  "isOn": "@{darkMode}",
  "onclick": "toggleDarkMode",
  "tintColor": "#007AFF"
}
```

#### Slider
Value slider component

**Attributes:**
| Attribute | Type | Description | Example |
|:----------|:-----|:------------|:--------|
| `value` | float/string | Current value | `"@{volume}"` |
| `minValue` | float | Minimum value | `0` |
| `maxValue` | float | Maximum value | `100` |
| `onValueChange` | string | Change handler | `"updateVolume"` |
| `steps` | int | Number of steps | `10` |

**Example:**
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
Checkbox component

**Attributes:**
| Attribute | Type | Description | Example |
|:----------|:-----|:------------|:--------|
| `bind` | string | Checked state | `"@{isChecked}"` |
| `label` | string | Checkbox label | `"I agree"` |
| `onValueChange` | string | Change handler | `"toggleAgreement"` |
| `checkColor` | string | Check color | `"#007AFF"` |

**Example:**
```json
{
  "type": "Check",
  "bind": "@{termsAccepted}",
  "label": "I accept the terms and conditions",
  "onValueChange": "toggleTerms"
}
```

### Container Components

#### View
Basic container with flexible layout

**Attributes:**
| Attribute | Type | Description | Example |
|:----------|:-----|:------------|:--------|
| `orientation` | string | Layout direction | `"vertical"` |
| `padding` | float/array | Internal padding | `16` |
| `margins` | float/array | External margins | `[8, 0]` |
| `background` | string | Background color | `"#FFFFFF"` |
| `cornerRadius` | float | Corner radius | `12` |
| `shadow` | object/string | Shadow config | `"#000000"` |
| `align` | string | Content alignment | `"center"` |
| `child` | array | Child components | `[...]` |

**Example:**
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
Scrollable container

**Attributes:**
| Attribute | Type | Description | Example |
|:----------|:-----|:------------|:--------|
| `orientation` | string | Scroll direction | `"vertical"` |
| `horizontalScroll` | boolean | Horizontal scroll | `false` |
| `child` | array | Scrollable content | `[...]` |

**Example:**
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

### List Components

#### Collection (LazyColumn/LazyGrid)
Efficient list/grid component

**Attributes:**
| Attribute | Type | Description | Example |
|:----------|:-----|:------------|:--------|
| `bind` | string | Data source | `"@{items}"` |
| `columns` | int | Grid columns | `2` |
| `spacing` | float | Item spacing | `8` |
| `contentPadding` | float/array | Content padding | `16` |
| `cell` | object | Item template | `{...}` |

**Example:**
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

## Layout Attributes

### Size & Position

| Attribute | Type | Description |
|:----------|:-----|:------------|
| `width` | string/float | Component width (`"matchParent"`, `"wrapContent"`, or dp value) |
| `height` | string/float | Component height |
| `weight` | float | Flex weight in Row/Column |
| `minWidth` | float | Minimum width |
| `maxWidth` | float | Maximum width |
| `minHeight` | float | Minimum height |
| `maxHeight` | float | Maximum height |
| `aspectRatio` | float | Width/height ratio |

### Spacing

| Attribute | Type | Description |
|:----------|:-----|:------------|
| `padding` | float/array | Internal padding |
| `margins` | float/array | External margins |
| `paddingTop` | float | Top padding |
| `paddingBottom` | float | Bottom padding |
| `paddingLeft` | float | Left padding |
| `paddingRight` | float | Right padding |

### Visual

| Attribute | Type | Description |
|:----------|:-----|:------------|
| `background` | string | Background color |
| `cornerRadius` | float | Corner radius |
| `borderWidth` | float | Border width |
| `borderColor` | string | Border color |
| `alpha` | float | Opacity (0.0-1.0) |
| `visibility` | string | Visibility state |

## Data Binding

### Variable Binding
Use `@{variableName}` to bind to ViewModel properties:

```json
{
  "type": "Label",
  "text": "@{userName}",
  "visibility": "@{isLoggedIn ? 'visible' : 'gone'}"
}
```

### Text Interpolation
Combine static text with variables:

```json
{
  "type": "Label",
  "text": "Welcome, @{firstName} @{lastName}!"
}
```

### Conditional Expressions
Use ternary operators for conditional values:

```json
{
  "type": "Button",
  "text": "@{isLoading ? 'Loading...' : 'Submit'}",
  "enabled": "@{!isLoading}"
}
```

## Event Handling

Events are mapped to ViewModel methods:

| Event | Description | Example |
|:------|:------------|:--------|
| `onclick` | Click/tap event | `"handleClick"` |
| `onTextChange` | Text input change | `"updateText"` |
| `onValueChange` | Value change | `"updateValue"` |
| `onCheckedChange` | Toggle change | `"toggleState"` |

## Platform Notes

### Compose-Specific Features
- Modifiers are built from JSON attributes
- State management via ViewModel
- Composable functions generated from JSON

### Limitations
- Some UIKit/SwiftUI features may not have direct Compose equivalents
- Custom gesture recognizers require additional implementation
- Complex animations need custom code

## Best Practices

1. **Use Data Binding** for dynamic content
2. **Minimize Nesting** for better performance
3. **Reuse Components** with includes
4. **Optimize Lists** with proper keys
5. **Test on Devices** for accurate rendering