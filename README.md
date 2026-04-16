# tanvrit-sdk · ui

> Shared UI component library — design tokens, adaptive layouts, reusable Composables for all Tanvrit apps.

[![Maven](https://img.shields.io/badge/maven.tanvrit.com-1.0.12-blue)](https://maven.tanvrit.com)
![KMP](https://img.shields.io/badge/Kotlin_Multiplatform-|_Android_|_ui-android_|\n|_iOS_|_ui-iosarm64_|\n|_JVM_|_ui-jvm_|\n|_JS_|_ui-js_|\n|_WasmJS_|_ui-wasmjs_|\n|_Linux_x64_|_ui-linuxx64_|-blueviolet)

## Install

### Option A — Tanvrit Gradle plugin (recommended)

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        gradlePluginPortal()
        maven("https://maven.tanvrit.com")
    }
}

// build.gradle.kts
plugins {
    id("com.tanvrit.sdk") version "1.0.12"
}

tanvrit {
    version = "1.0.12"
    modules = listOf("ui")
}
```

### Option B — Direct dependency

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        maven("https://maven.tanvrit.com")
    }
}

// build.gradle.kts
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation("com.tanvrit:ui:1.0.12")
        }
    }
}
```

## Targets

| Platform | Artifact suffix |
|----------|----------------|
| Android | ui-android |\n| iOS | ui-iosarm64 |\n| JVM | ui-jvm |\n| JS | ui-js |\n| WasmJS | ui-wasmjs |\n| Linux x64 | ui-linuxx64 |

## Quick start

```kotlin
// In your Composable
TanvritTheme {
    TanvritButton(
        text = "Get started",
        onClick = { /* ... */ }
    )
}
```

## Resources

- Full SDK source: [tanvrit/sdk](https://github.com/tanvrit/sdk)
- All modules: [maven.tanvrit.com](https://maven.tanvrit.com)
- Issues: [tanvrit/sdk/issues](https://github.com/tanvrit/sdk/issues)
