# CLI Commands - kjui Reference

**English** | [日本語](CLI-Commands-ja.md)

The `kjui` command-line tool provides comprehensive functionality for managing KotlinJsonUI projects. This document covers all available commands and their options.

## Installation

### Automatic Installation (Recommended)

```bash
# One-line installer with automatic Ruby setup
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash

# Install specific version
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -v 1.0.0

# Install in custom directory
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -d ./my-project

# Install for XML mode
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -m xml

# Skip bundle install
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -s
```

The bootstrap installer automatically:
- Checks Ruby version and installs if needed (via rbenv/rvm)
- Verifies Node.js for hot reload functionality
- Downloads and installs kjui_tools
- Installs all Ruby dependencies
- Sets up your environment

### Manual Installation

```bash
# Clone the repository
git clone https://github.com/Tai-Kimura/KotlinJsonUI.git
cd KotlinJsonUI/kjui_tools

# Install dependencies
bundle install

# Make executable
chmod +x bin/kjui

# Add to PATH (optional)
export PATH="$PATH:$(pwd)/bin"
```

## Global Options

These options are available for all commands:

| Option | Description |
|:-------|:------------|
| `--help`, `-h` | Show help message |
| `--version`, `-v` | Show version information |
| `--debug` | Enable debug output |
| `--verbose` | Enable verbose output |

## Commands Overview

| Command | Alias | Description |
|:--------|:------|:------------|
| `init` | - | Initialize a new KotlinJsonUI project |
| `setup` | - | Set up project structure and dependencies |
| `generate` | `g` | Generate views, components, and other code |
| `build` | `b` | Build project and generate code from JSON |
| `hotload` | `hot` | Manage hot reload server |
| `watch` | `w` | Watch for file changes (planned) |
| `validate` | - | Validate JSON syntax |
| `clean` | - | Clean generated files and cache |

## Command Details

### kjui init

Initialize a new KotlinJsonUI project.

```bash
kjui init [options]
```

**Options:**
| Option | Description | Default |
|:-------|:------------|:--------|
| `--mode MODE` | Project mode: `compose`, `xml`, or `all` | `all` |
| `--name NAME` | Project name | Current directory name |
| `--package PACKAGE` | Package name | `com.example.app` |
| `--path PATH` | Project path | Current directory |
| `--skip-git` | Skip Git initialization | false |

**Examples:**
```bash
# Initialize Compose-only project
kjui init --mode compose --name MyApp

# Initialize with custom package
kjui init --package com.company.myapp

# Initialize in specific directory
kjui init --path ~/Projects/MyApp
```

### kjui setup

Set up project structure and install dependencies.

```bash
kjui setup [options]
```

**Options:**
| Option | Description | Default |
|:-------|:------------|:--------|
| `--force` | Overwrite existing files | false |
| `--skip-deps` | Skip dependency installation | false |
| `--mode MODE` | Setup mode | Auto-detect |

**Examples:**
```bash
# Basic setup
kjui setup

# Force overwrite existing structure
kjui setup --force

# Setup without installing dependencies
kjui setup --skip-deps
```

### kjui generate (g)

Generate various components and views.

```bash
kjui generate <type> <name> [options]
kjui g <type> <name> [options]
```

#### Generate Types

##### view
Generate a new view with associated files.

```bash
kjui g view <ViewName> [options]
```

**Options:**
| Option | Description | Default |
|:-------|:------------|:--------|
| `--root` | Set as root view | false |
| `--mode MODE` | Generation mode | Auto-detect |
| `--skip-viewmodel` | Skip ViewModel generation | false |
| `--skip-data` | Skip data model generation | false |
| `--template TEMPLATE` | Use custom template | - |

**Examples:**
```bash
# Generate basic view
kjui g view HomeView

# Generate root view
kjui g view MainActivity --root

# Generate view without ViewModel
kjui g view SimpleView --skip-viewmodel
```

**Generated Files:**
- Compose mode:
  - `views/home_view/HomeView.kt`
  - `viewmodels/HomeViewViewModel.kt`
  - `data/HomeViewData.kt`
  - `assets/Layouts/home_view.json`

- XML mode:
  - `views/HomeActivity.kt` or `views/HomeFragment.kt`
  - `bindings/HomeBinding.kt` (after build)
  - `assets/Layouts/home.json`

##### collection
Generate collection view with cell template.

```bash
kjui g collection <ViewName>/<CellName> [options]
```

**Options:**
| Option | Description | Default |
|:-------|:------------|:--------|
| `--columns NUM` | Number of columns | 1 |
| `--orientation ORIENT` | Scroll orientation | vertical |
| `--type TYPE` | Collection type | list |

**Examples:**
```bash
# Generate list with cell
kjui g collection ProductList/ProductCell

# Generate grid with 2 columns
kjui g collection PhotoGrid/PhotoCell --columns 2

# Generate horizontal list
kjui g collection StoryList/StoryCell --orientation horizontal
```

##### converter
Generate custom component converter.

```bash
kjui g converter <ComponentName> [options]
```

**Options:**
| Option | Description | Default |
|:-------|:------------|:--------|
| `--base BASE` | Base component type | View |
| `--attributes ATTRS` | Custom attributes | - |

**Examples:**
```bash
# Generate custom card component
kjui g converter CustomCard

# Generate with specific base
kjui g converter AnimatedButton --base Button

# Generate with custom attributes
kjui g converter BadgeView --attributes "count,color,position"
```

##### model
Generate data model class.

```bash
kjui g model <ModelName> [options]
```

**Options:**
| Option | Description | Default |
|:-------|:------------|:--------|
| `--fields FIELDS` | Model fields | - |
| `--parcelable` | Make Parcelable | false |
| `--serializable` | Make Serializable | false |

**Examples:**
```bash
# Generate basic model
kjui g model User

# Generate with fields
kjui g model Product --fields "id:Int,name:String,price:Double"

# Generate Parcelable model
kjui g model Order --parcelable
```

### kjui build (b)

Build project and generate code from JSON files.

```bash
kjui build [options]
```

**Options:**
| Option | Description | Default |
|:-------|:------------|:--------|
| `--mode MODE` | Build mode | Auto-detect |
| `--clean` | Clean before build | false |
| `--watch` | Watch for changes | false |
| `--skip-validation` | Skip JSON validation | false |
| `--output PATH` | Output directory | Default paths |

**Features:**

#### Automatic Resource Generation (New)
When running `kjui build`, the tool now automatically extracts and generates Android resources:

- **String Resources**: Automatically extracts text strings from JSON layouts and adds them to `strings.xml`
  - Detects strings in `text`, `hint`, `placeholder`, `label`, and `prompt` attributes
  - Generates snake_case resource keys
  - Updates `res/values/strings.xml` automatically
  - Generated converters use `stringResource(R.string.xxx)` when available

- **Color Resources**: Automatically extracts colors and adds them to `colors.xml`
  - Detects color values in all color-related attributes
  - Updates `res/values/colors.xml` automatically
  - Generated code uses `colorResource(R.color.xxx)` when available

**Examples:**
```bash
# Basic build
kjui build

# Clean build
kjui build --clean

# Build with watch mode
kjui build --watch

# Build specific mode
kjui build --mode compose

# Build for XML mode (generates XML layouts and resources)
kjui build --mode xml
```

**Resource Generation Example:**
```json
// Input: assets/Layouts/home.json
{
  "class": "Text",
  "text": "welcome_message",
  "textColor": "#FF5722"
}
```

After running `kjui build`:
```xml
<!-- Generated: res/values/strings.xml -->
<string name="home_welcome_message">Welcome Message</string>

<!-- Generated: res/values/colors.xml -->
<color name="home_text_color">#FF5722</color>
```

```kotlin
// Generated Compose code uses resources
Text(
  text = stringResource(R.string.home_welcome_message),
  color = colorResource(R.color.home_text_color)
)
```

### kjui hotload (hot)

Manage hot reload server for real-time UI updates.

```bash
kjui hotload <action> [options]
```

**⚠️ Important Limitations:**
- **Hot reload is only available for Compose mode**
- **XML mode does not support hot reload** - XML layouts are generated at build time and require recompilation
- For XML projects, use `kjui build --watch` to automatically regenerate layouts when JSON files change

**🔧 Required Configuration for Hot Reload:**

#### 1. Network Security Configuration
Create `res/xml/network_security_config.xml`:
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

#### 2. Debug-only AndroidManifest
Create `src/debug/AndroidManifest.xml`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:networkSecurityConfig="@xml/network_security_config"
        android:usesCleartextTraffic="true">
    </application>
</manifest>
```

#### 3. Build Configuration
Configure `build.gradle.kts` with debug/release build types:
```kotlin
android {
    buildTypes {
        debug {
            isDebuggable = true
            isMinifyEnabled = false
            applicationIdSuffix = ".debug"
            
            // Enable hot reload for debug builds
            buildConfigField("boolean", "ENABLE_HOT_RELOAD", "true")
        }
        
        release {
            isDebuggable = false
            isMinifyEnabled = true
            
            // Disable hot reload for release builds
            buildConfigField("boolean", "ENABLE_HOT_RELOAD", "false")
        }
    }
    
    // Optional: Add flavors for different environments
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

#### Actions

##### listen
Start hot reload server (Compose mode only).

```bash
kjui hotload listen [options]
```

**Options:**
| Option | Description | Default |
|:-------|:------------|:--------|
| `--port PORT` | Server port | 8080 |
| `--host HOST` | Server host | localhost |
| `--layouts PATH` | Layouts directory | assets/Layouts |
| `--styles PATH` | Styles directory | assets/Styles |

**Examples:**
```bash
# Start server on default port (Compose mode only)
kjui hotload listen

# Start on custom port
kjui hotload listen --port 3000

# Specify custom paths
kjui hotload listen --layouts ./custom/layouts
```

**Mode Compatibility:**
| Mode | Hot Reload Support | Alternative |
|:-----|:-------------------|:------------|
| Compose | ✅ Full support | Use `kjui hotload listen` |
| XML | ❌ Not supported | Use `kjui build --watch` + rebuild |
| Hybrid | ⚠️ Compose views only | XML views require rebuild |

##### stop
Stop hot reload server.

```bash
kjui hotload stop
```

##### status
Check server status.

```bash
kjui hotload status
```

##### restart
Restart hot reload server.

```bash
kjui hotload restart [options]
```

### kjui validate

Validate JSON syntax and structure.

```bash
kjui validate [paths...] [options]
```

**Options:**
| Option | Description | Default |
|:-------|:------------|:--------|
| `--strict` | Strict validation | false |
| `--fix` | Auto-fix issues | false |
| `--format` | Format JSON | false |

**Examples:**
```bash
# Validate all layouts
kjui validate

# Validate specific file
kjui validate assets/Layouts/home.json

# Validate with auto-fix
kjui validate --fix

# Validate and format
kjui validate --format
```

### kjui clean

Clean generated files and cache.

```bash
kjui clean [options]
```

**Options:**
| Option | Description | Default |
|:-------|:------------|:--------|
| `--all` | Clean everything | false |
| `--cache` | Clean cache only | false |
| `--generated` | Clean generated files only | false |
| `--force` | Force clean without confirmation | false |

**Examples:**
```bash
# Basic clean
kjui clean

# Clean everything
kjui clean --all

# Clean cache only
kjui clean --cache

# Force clean without confirmation
kjui clean --force
```

## Configuration File

Create `kjui.config.json` in your project root:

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

## Environment Variables

| Variable | Description | Default |
|:---------|:------------|:--------|
| `KJUI_MODE` | Default project mode | - |
| `KJUI_CONFIG` | Config file path | `kjui.config.json` |
| `KJUI_DEBUG` | Enable debug mode | false |
| `KJUI_CACHE_DIR` | Cache directory | `.kjui_cache` |
| `KJUI_TEMPLATES_DIR` | Templates directory | - |

## Working with Different Project Types

### Jetpack Compose Projects

```bash
# Initialize
kjui init --mode compose

# Generate Compose view
kjui g view HomeScreen

# Build for Compose
kjui build --mode compose

# Start hot reload
kjui hotload listen
```

### Android Views (XML) Projects

```bash
# Initialize
kjui init --mode xml

# Generate Activity
kjui g view MainActivity --root

# Build for XML
kjui build --mode xml
```

### Hybrid Projects

```bash
# Initialize for both
kjui init --mode all

# Generate with specific mode
kjui g view ComposeScreen --mode compose
kjui g view XmlActivity --mode xml

# Build all
kjui build --mode all
```

## Advanced Usage

### Custom Templates

Create custom templates in `.kjui_templates/`:

```bash
# Create template directory
mkdir -p .kjui_templates/view

# Create custom template
cat > .kjui_templates/view/custom_view.kt.erb << 'EOF'
package <%= package %>.views

@Composable
fun <%= name %>() {
    // Custom implementation
}
EOF

# Use custom template
kjui g view MyView --template custom_view
```

### Batch Operations

```bash
# Generate multiple views
for view in Home Profile Settings; do
  kjui g view $view
done

# Build and watch
kjui build --watch &
kjui hotload listen
```

### CI/CD Integration

```bash
# CI build script
#!/bin/bash
kjui clean --all --force
kjui validate --strict
kjui build --mode release --clean
```

## Troubleshooting

### Common Issues

**Command not found:**
```bash
# Ensure kjui is in PATH
export PATH="$PATH:/path/to/kjui_tools/bin"

# Or use full path
/path/to/kjui_tools/bin/kjui <command>
```

**Permission denied:**
```bash
# Make executable
chmod +x bin/kjui
```

**Bundle not installed:**
```bash
# Install Ruby dependencies
bundle install

# Or with specific Ruby version
rbenv exec bundle install
```

**Hot reload connection failed:**
```bash
# Check ADB forward
adb forward tcp:8080 tcp:8080

# Check server status
kjui hotload status

# Restart server
kjui hotload restart
```

## Best Practices

1. **Use configuration file** - Define project settings in `kjui.config.json`
2. **Validate before build** - Run `kjui validate` to catch errors early
3. **Clean builds periodically** - Use `kjui build --clean` for fresh builds
4. **Use hot reload in development** - Speeds up UI iteration significantly
5. **Organize layouts** - Use subdirectories for feature-based organization
6. **Version control generated files** - Commit generated code for consistency

## See Also

- [[Installation]] - Detailed installation guide
- [[Project-Structure]] - Understanding project layout
- [[Hot-Reload]] - Hot reload setup and usage
- [[All-Attributes]] - Complete attribute reference
- [[Component-Reference]] - Component documentation