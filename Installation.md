# Installation Guide

**English** | [日本語](Installation-ja.md)

This guide covers the complete installation process for KotlinJsonUI, including library setup, CLI tools, and project configuration.

## Prerequisites

Before installing KotlinJsonUI, ensure you have the following:

### Required
- **Android Studio**: Arctic Fox (2020.3.1) or later
- **Kotlin**: 1.8.0 or later
- **Android SDK**: API level 24 (Android 7.0) or higher
- **Gradle**: 7.0 or later

### For CLI Tools
- **Ruby**: 2.7 or later
- **Bundler**: 2.0 or later
- **Node.js**: 14.0 or later (for hot reload)
- **Git**: For cloning repositories

### For Jetpack Compose Projects
- **Jetpack Compose BOM**: 2024.02.00 or later
- **Kotlin Compiler Extension**: 1.5.0 or later

## Installation Methods

### Method 1: Quick Start (Recommended)

#### One-Line Installation

```bash
# Install latest version with automatic setup
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash

# Or install specific version
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -v 1.0.0

# Install in specific directory
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -d ./my-project

# Install for XML mode
curl -fsSL https://raw.githubusercontent.com/Tai-Kimura/KotlinJsonUI/main/installer/bootstrap.sh | bash -s -- -m xml
```

The bootstrap script automatically:
- ✅ Checks and installs Ruby (via rbenv/rvm if available)
- ✅ Verifies Node.js for hot reload
- ✅ Downloads and installs kjui_tools
- ✅ Sets up all dependencies
- ✅ Configures your environment

#### Add Library to Project

Add to your module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("io.github.tai-kimura:kotlinjsonui:1.0.0")
    
    // Dynamic module for debug builds (hot reload support)
    debugImplementation("io.github.tai-kimura:kotlinjsonui-dynamic:1.0.0")
    
    // For Jetpack Compose support
    implementation(platform("androidx.compose:compose-bom:2024.02.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
```

#### Initialize Your Project

```bash
# From your Android project root
kjui_tools/bin/kjui init --mode compose
```

### Method 2: Manual Installation

#### Step 1: Library Setup

1. **Add repository to project-level `build.gradle.kts`:**

```kotlin
allprojects {
    repositories {
        google()
        mavenCentral()
    }
}
```

2. **Add dependencies to module-level `build.gradle.kts`:**

```kotlin
android {
    compileSdk = 34
    
    defaultConfig {
        minSdk = 24
        targetSdk = 34
    }
    
    buildFeatures {
        compose = true  // For Compose projects
        viewBinding = true  // For XML projects
    }
    
    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.8"
    }
}

dependencies {
    // Core library
    implementation("io.github.tai-kimura:kotlinjsonui:1.0.0")
    
    // Dynamic module for debug builds
    debugImplementation("io.github.tai-kimura:kotlinjsonui-dynamic:1.0.0")
    
    // For Compose projects
    val composeBom = platform("androidx.compose:compose-bom:2024.02.00")
    implementation(composeBom)
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.activity:activity-compose:1.8.2")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
    
    // For XML projects
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.11.0")
    implementation("androidx.constraintlayout:constraintlayout:2.1.4")
    
    // Image loading
    implementation("io.coil-kt:coil-compose:2.5.0")  // For Compose
    implementation("com.github.bumptech.glide:glide:4.16.0")  // For XML
    
    // Networking (optional)
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")
    
    // Debug tools
    debugImplementation("androidx.compose.ui:ui-tooling")
}
```

#### Step 2: CLI Tools Setup

1. **Install Ruby (if not already installed):**

```bash
# macOS
brew install ruby

# Ubuntu/Debian
sudo apt-get install ruby-full

# Windows (using RubyInstaller)
# Download from https://rubyinstaller.org/
```

2. **Install Bundler:**

```bash
gem install bundler
```

3. **Clone and setup KotlinJsonUI tools:**

```bash
# Clone repository
git clone https://github.com/Tai-Kimura/KotlinJsonUI.git
cd KotlinJsonUI/kjui_tools

# Install dependencies
bundle install

# Create symbolic link (optional)
sudo ln -s $(pwd)/bin/kjui /usr/local/bin/kjui

# Or add to PATH
echo 'export PATH="$PATH:'$(pwd)'/bin"' >> ~/.bashrc
source ~/.bashrc
```

#### Step 3: Initialize Application

1. **Initialize KotlinJsonUI in your Application class:**

```kotlin
// MyApplication.kt
import android.app.Application
import com.kotlinjsonui.core.KotlinJsonUI

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        
        // Initialize KotlinJsonUI
        KotlinJsonUI.initialize(this)
    }
}
```

2. **Update AndroidManifest.xml:**

```xml
<application
    android:name=".MyApplication"
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:theme="@style/Theme.MyApp">
    
    <!-- For hot reload support -->
    <uses-library
        android:name="org.apache.http.legacy"
        android:required="false" />
        
    <!-- Your activities -->
    
</application>

<!-- For hot reload network permission -->
<uses-permission android:name="android.permission.INTERNET" />
```

## Project Setup

### For New Projects

1. **Create a new Android project in Android Studio**

2. **Initialize KotlinJsonUI:**

```bash
cd /path/to/your/project
kjui init --mode compose --name MyApp --package com.example.myapp
```

3. **Setup project structure:**

```bash
kjui setup
```

This creates:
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

### For Existing Projects

1. **Add dependencies** (see Manual Installation above)

2. **Create configuration file:**

```bash
kjui init --mode compose
```

3. **Migrate existing views gradually:**

```bash
# Generate wrapper for existing activity
kjui g view MainActivity --wrap-existing
```

## Configuration

### Create `kjui.config.json`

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

## Platform-Specific Setup

### Jetpack Compose Setup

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
                // Your compose content
                MainView()
            }
        }
    }
}
```

### Android Views (XML) Setup

```kotlin
// MainActivity.kt
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import com.kotlinjsonui.core.KotlinJsonUI

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        // Load JSON layout
        val binding = KotlinJsonUI.loadLayout(this, "main_activity")
        setContentView(binding.root)
    }
}
```

## Verify Installation

### 1. Check CLI Tools

```bash
# Check version
kjui version

# Run diagnostics
kjui doctor

# Expected output:
# ✓ Ruby version: 3.0.0
# ✓ Bundler version: 2.3.0
# ✓ Node.js version: 18.0.0
# ✓ Android SDK found
# ✓ Gradle found
```

### 2. Create Test View

```bash
# Generate test view
kjui g view TestView

# Build
kjui build

# Start hot reload
kjui hotload listen
```

### 3. Test in App

```kotlin
// Add to your activity/compose
TestView()  // For Compose
// or
KotlinJsonUI.loadLayout(this, "test_view")  // For XML
```

## Troubleshooting

### Common Issues

**Gradle sync failed:**
```kotlin
// Ensure you have the correct repositories
repositories {
    google()
    mavenCentral()
}
```

**CLI command not found:**
```bash
# Use full path
/path/to/kjui_tools/bin/kjui <command>

# Or add to PATH permanently
echo 'export PATH="$PATH:/path/to/kjui_tools/bin"' >> ~/.bashrc
```

**Bundle install fails:**
```bash
# Install missing dependencies
gem install bundler
bundle update --bundler

# Use specific Ruby version
rbenv local 3.0.0
bundle install
```

**Hot reload not connecting:**
```bash
# Forward ADB port
adb forward tcp:8080 tcp:8080

# Check firewall settings
# Ensure device/emulator has internet permission
```

**Compose version conflicts:**
```kotlin
// Use BOM for consistent versions
implementation(platform("androidx.compose:compose-bom:2024.02.00"))
```

## Next Steps

After successful installation:

1. Read the [[Quick-Start]] guide
2. Explore [[Component-Reference]]
3. Learn about [[Data-Binding]]
4. Set up [[Hot-Reload]]
5. Check [[CLI-Commands]] reference

## Updating KotlinJsonUI

### Update Library

```kotlin
// Update version in build.gradle.kts
implementation("io.github.tai-kimura:kotlinjsonui:1.1.0")
debugImplementation("io.github.tai-kimura:kotlinjsonui-dynamic:1.1.0")
```

### Update CLI Tools

```bash
cd /path/to/KotlinJsonUI
git pull origin main
cd kjui_tools
bundle update
```

## Uninstallation

### Remove from Project

1. Remove dependencies from `build.gradle.kts`
2. Delete `kjui.config.json`
3. Remove generated files and directories

### Remove CLI Tools

```bash
# Remove symbolic link
sudo rm /usr/local/bin/kjui

# Remove repository
rm -rf /path/to/KotlinJsonUI

# Remove from PATH
# Edit ~/.bashrc and remove the PATH export line
```

## Support

- **Documentation**: [KotlinJsonUI Wiki](https://github.com/Tai-Kimura/KotlinJsonUI/wiki)
- **Issues**: [GitHub Issues](https://github.com/Tai-Kimura/KotlinJsonUI/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Tai-Kimura/KotlinJsonUI/discussions)

## See Also

- [[Quick-Start]] - Get started quickly
- [[Project-Structure]] - Understanding project layout
- [[CLI-Commands]] - Complete CLI reference
- [[Hot-Reload]] - Setting up hot reload