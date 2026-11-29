# Sora Maven

[简体中文](README.cn.md) | English

Static read-only Maven repository served via GitHub Pages at **`https://sadami3066.github.io/Sora-Maven`**. Published automatically by CI workflows from [`Sadami3066/Sora`](https://github.com/Sadami3066/Sora) and [`Sadami3066/Sora-KotlinSDK`](https://github.com/Sadami3066/Sora-KotlinSDK); do not hand-edit files under `io/`.

## Coordinates

| Artifact | Latest | Source Repository |
|---|---|---|
| `io.github.sadami3066.sora:plugin-api` | `2.0.2` | [`Sora` (`apps/android/plugin-api`)](https://github.com/Sadami3066/Sora) |
| `io.github.sadami3066.sora:design` | `1.1.0` | [`Sora` (`apps/android/design`)](https://github.com/Sadami3066/Sora) |
| `io.github.sadami3066.sora.sdk:pi-coding-agent` (`-android` / `-jvm`) | `0.7.1` | [`Sora-KotlinSDK`](https://github.com/Sadami3066/Sora-KotlinSDK) |
| `io.github.sadami3066.sora.sdk:pi-ai` / `pi-agent` / `pi-mcp` (`-android` / `-jvm`) | `0.7.1` | [`Sora-KotlinSDK`](https://github.com/Sadami3066/Sora-KotlinSDK) |

## Gradle Configuration

In your plugin project (`settings.gradle.kts` & `build.gradle.kts`):

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        maven("https://sadami3066.github.io/Sora-Maven") {
            content {
                includeGroup("io.github.sadami3066.sora")
                includeGroup("io.github.sadami3066.sora.sdk")
            }
        }
        google()
        mavenCentral()
    }
}
```

```kotlin
// External .ddp plugins MUST use compileOnly (the host app provides these classes at runtime)
dependencies {
    compileOnly("io.github.sadami3066.sora:plugin-api:2.0.2")
}
```

For full plugin setup, `plugins/template/`, and ABI rules, see [Sora Plugin Developer Docs](https://github.com/Sadami3066/Sora/blob/main/docs/plugins/README.md).

## License

- `io.github.sadami3066.sora:*` (`plugin-api`, `design`): [Apache-2.0](LICENSE)
- `io.github.sadami3066.sora.sdk:*`: MIT (see [Sora-KotlinSDK](https://github.com/Sadami3066/Sora-KotlinSDK/blob/main/LICENSE))
