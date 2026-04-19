# KotlinJsonUI 1.0.2

**English** | [日本語](Home-ja.md)

**The JSON-driven UI framework for Android that supports both Android Views and Jetpack Compose.** Build native Android interfaces using simple JSON definitions and automatic code generation.

## 🚨 IMPORTANT: Version 1.0.2 Required

**Please update to version 1.0.2 immediately** - This version contains critical bug fixes for Hot Reload functionality. Hot Reload will not work properly without this update.

## 🎉 What's New in 1.0.2

### Critical Bug Fixes
- **🔥 Hot Reload Fix**: Fixed critical issues preventing Hot Reload from functioning properly
- **🛠️ Stability Improvements**: Enhanced overall framework stability

### Version 1.0.0 Features

### Complete Framework Release
- **🏗️ Dual Platform Architecture**: Full support for Android Views and Jetpack Compose
- **📊 35+ Components**: Complete component library with dynamic rendering
- **🔄 Dynamic Mode Support**: Real-time UI updates without rebuilding (Debug builds)
- **🛠️ CLI Tools**: Comprehensive kjui command-line tools for project management
- **🔥 Hot Reload**: Instant UI updates during development

## 🚀 Key Features

### Dual Platform Support
Write once in JSON, deploy to both Android Views and Jetpack Compose:
- **Unified JSON Format** - Single definition works for both platforms
- **Automatic Code Generation** - ViewModels and data models created automatically
- **Smart Mode Switching** - Dynamic mode for development, static mode for production
- **Full Feature Parity** - All components work seamlessly across both platforms

### Modern Architecture
- **Structured Codebase** - Clear separation between Android Views and Compose implementations
- **Enhanced CLI Tools** - `kjui_tools` for project setup, code generation, and hot reload
- **Optimized Performance** - Dynamic rendering in debug, compiled code in release

## 📋 Requirements

- Android Studio Arctic Fox or later
- Kotlin 1.8+
- Android SDK 24+ (Android 7.0+)
- Jetpack Compose BOM 2024.02.00+ (for Compose mode)
- Ruby 2.7+ (for CLI tools)
- Node.js 14+ (for hot reload)

## 🎯 Quick Start

### 1. Add KotlinJsonUI to your project

Add to your module's `build.gradle.kts`:
```gradle
dependencies {
    implementation("io.github.tai-kimura:kotlinjsonui:1.0.2")
    
    // Dynamic module for debug builds (hot reload support)
    debugImplementation("io.github.tai-kimura:kotlinjsonui-dynamic:1.0.2")
```

### 2. Install CLI Tools

```bash
# One-line installer (recommended)
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash

# Or install specific version (1.0.2 required for Hot Reload)
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -v 1.0.2
```

The installer automatically handles Ruby setup, dependencies, and configuration.

### 3. Initialize Your Project

```bash
# Choose your platform
kjui init --mode compose    # Jetpack Compose only
kjui init --mode xml        # Android Views only  
kjui init --mode all        # Both platforms

# Setup project structure
kjui setup
```

### 4. Create Your First View

**For Jetpack Compose:**
```bash
kjui g view HomeView --root
```

This generates:
- `views/home_view/HomeView.kt` - Your Compose view
- `viewmodels/HomeViewViewModel.kt` - ViewModel with business logic
- `data/HomeViewData.kt` - Data model
- `assets/Layouts/home_view.json` - JSON layout definition

### 5. Define Your Layout

Edit `assets/Layouts/home_view.json`:
```json
{
  "type": "SafeAreaView",
  "id": "main_container",
  "background": "#FFFFFF",
  "child": [
    {
      "type": "Label",
      "id": "welcome_text",
      "text": "Welcome to KotlinJsonUI!",
      "fontSize": 24,
      "fontColor": "#000000",
      "textAlign": "Center"
    },
    {
      "type": "Button",
      "id": "get_started",
      "text": "Get Started",
      "onclick": "handleGetStarted",
      "background": "#007AFF",
      "fontColor": "#FFFFFF",
      "cornerRadius": 8,
      "padding": [12, 24]
    }
  ]
}
```

### 6. Build and Run

```bash
# Generate code from JSON
kjui build

# Start hot reload for instant updates
kjui hotload listen
```

## 🏗️ Project Structure

### Jetpack Compose Mode
```
YourApp/
├── assets/
│   ├── Layouts/                  # JSON definitions
│   └── Styles/                   # Reusable styles
├── views/                        # Compose views
│   └── home_view/
│       └── HomeView.kt           # Generated view
├── viewmodels/                   # ViewModels
└── data/                         # Data models
```

### Android Views Mode
```
YourApp/
├── assets/
│   ├── Layouts/                  # JSON definitions
│   └── Styles/                   # Reusable styles
├── views/                        # Activities/Fragments
├── bindings/                     # Generated bindings
└── core/                         # Base classes
```

## 🔥 Hot Reload Development

See your changes instantly without recompiling:

```bash
# Start the server
kjui hotload listen

# Edit any JSON file - changes appear immediately
# Works with both Android Views and Jetpack Compose
```

## 📱 Component Support

All components work across both platforms:

| Component | Android Views | Jetpack Compose |
|:----------|:--------------|:----------------|
| Label/Text | ✅ Full | ✅ Full |
| Button | ✅ Full | ✅ Full |
| TextField | ✅ Full | ✅ Full |
| Image | ✅ Full | ✅ Full |
| ScrollView | ✅ Full | ✅ Full |
| Table/List | ✅ Full | ✅ Full |
| Collection | ✅ Full | ✅ Full |
| Switch | ✅ Full | ✅ Full |
| Slider | ✅ Full | ✅ Full |
| Progress | ✅ Full | ✅ Full |
| And 25+ more... | | |

## 🎨 JSON Layout System

### Basic Structure
```json
{
  "type": "View",
  "id": "my_view",
  "width": "matchParent",
  "height": "wrapContent",
  "child": [...]
}
```

### Data Binding
```json
{
  "data": [
    {
      "name": "userName",
      "class": "String",
      "defaultValue": "Guest"
    }
  ],
  "child": [
    {
      "type": "Label",
      "text": "@{userName}"  // Automatic binding
    }
  ]
}
```

### Styles
Create reusable styles in `assets/Styles/`:
```json
{
  "background": "#007AFF",
  "fontColor": "#FFFFFF",
  "cornerRadius": 8,
  "padding": 12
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

## 🔧 CLI Commands

```bash
# Project setup
kjui init [--mode compose|xml|all]     # Initialize project
kjui setup                              # Create structure

# View generation
kjui g view <name> [--root]            # Generate view
kjui g collection <View>/<Cell>        # Generate collection cell
kjui g converter <name>                # Generate custom component

# Building
kjui build [--mode compose|xml|all]    # Generate code
kjui build --clean                      # Clean cache and rebuild

# Hot reload
kjui hotload listen                    # Start server
kjui hotload stop                      # Stop server
```

## 🎯 Dynamic Mode (Debug Builds)

Automatic optimization based on build configuration:
- **DEBUG**: Dynamic mode - reads JSON at runtime for rapid development
- **RELEASE**: Static mode - uses generated code for optimal performance

```kotlin
// Automatic in debug builds
if (BuildConfig.DEBUG) {
    KotlinJsonUI.initialize(context)
    // Dynamic views available
}
```

## 📚 Documentation

### Core References
- [[All-Attributes]] - Complete attribute reference for all components
- [[Component-Reference]] - Detailed component documentation
- [[Data-Binding]] - Data binding system and expressions

### Guides
- [[Installation]] - Detailed setup instructions
- [[CLI-Commands]] - Complete CLI reference
- [[Hot-Reload]] - Live development workflow
- [[Custom-Components]] - Creating custom components

### Platform Specific
- [[Android-Views]] - Traditional Android View implementation
- [[Jetpack-Compose]] - Modern Compose implementation
- [[Migration-Guide]] - Moving between platforms

## 🚀 Example Projects

### Sample App
The repository includes a complete sample app demonstrating all features:
```bash
cd sample-app
./gradlew installDebug
```

## 🔄 Migration from SwiftJsonUI

KotlinJsonUI uses the same JSON format as SwiftJsonUI, making cross-platform development easier:
1. Copy JSON layouts from iOS project
2. Adjust platform-specific attributes
3. Generate Android code with `kjui build`

## 💡 Best Practices

1. **Choose Your Platform** - Start with Compose for new projects, Views for legacy
2. **Use Hot Reload** - Dramatically speeds up UI development
3. **Organize with Subdirectories** - Group related layouts by feature
4. **Create Reusable Styles** - Define once, use everywhere
5. **Leverage Data Binding** - Use `@{}` syntax for reactive updates

## 🐛 Troubleshooting

**Hot reload not working:**
```bash
# Check server status
adb forward tcp:8080 tcp:8080
# Restart server
kjui hotload stop && kjui hotload listen
```

**Build errors:**
```bash
# Clean and rebuild
kjui build --clean
# Validate JSON syntax
kjui validate
```

## 🔗 Related Projects

### SwiftJsonUI
The iOS counterpart to KotlinJsonUI, supporting both UIKit and SwiftUI:
- **Repository**: [SwiftJsonUI](https://github.com/Tai-Kimura/SwiftJsonUI)
- **Wiki**: [SwiftJsonUI Documentation](https://github.com/Tai-Kimura/SwiftJsonUI/wiki)
- **Features**: Same JSON format, cross-platform UI development

## 📬 Support

- **Issues**: [GitHub Issues](https://github.com/Tai-Kimura/KotlinJsonUI/issues)
- **Wiki**: [Documentation](https://github.com/Tai-Kimura/KotlinJsonUI/wiki)
- **Discussions**: [GitHub Discussions](https://github.com/Tai-Kimura/KotlinJsonUI/discussions)

## 📄 License

KotlinJsonUI is available under the MIT license.