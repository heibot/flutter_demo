# Flutter 开发环境搭建指南

## 🎯 环境搭建步骤

### 1. 系统要求
- **操作系统**: macOS 15.5+ (推荐)
- **内存**: 8GB+ (推荐16GB)
- **存储**: 10GB+ 可用空间

### 2. 安装Flutter SDK

#### 方法1: 官方安装
```bash
# 下载Flutter SDK
cd ~/development
curl -O https://storage.googleapis.com/flutter_infra_release/releases/stable/macos/flutter_macos_arm64_3.32.4-stable.tar.xz

# 解压
tar xf flutter_macos_arm64_3.32.4-stable.tar.xz

# 添加到PATH
echo 'export PATH="$PATH:$HOME/development/flutter/bin"' >> ~/.zshrc
source ~/.zshrc
```

#### 方法2: Homebrew安装
```bash
brew install flutter
```

### 3. 安装开发工具

#### Xcode (iOS开发必需)
```bash
# 从Mac App Store安装Xcode
# 或使用命令行
xcode-select --install

# 安装命令行工具
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -runFirstLaunch
```

#### Android Studio (Android开发)
```bash
# 下载并安装Android Studio
# https://developer.android.com/studio

# 安装Android SDK
# 在Android Studio中安装SDK Platform 34+
# 安装Android SDK Build-Tools
# 安装Android SDK Command-line Tools
```

#### VS Code (推荐编辑器)
```bash
# 安装VS Code
brew install --cask visual-studio-code

# 安装Flutter插件
# 在VS Code中搜索并安装:
# - Flutter
# - Dart
# - Flutter Widget Snippets
```

### 4. 安装CocoaPods (iOS开发)
```bash
# 使用Homebrew安装
brew install cocoapods

# 或使用gem安装
sudo gem install cocoapods
```

### 5. 环境验证
```bash
# 检查Flutter环境
flutter doctor

# 检查可用设备
flutter devices

# 检查可用模拟器
flutter emulators
```

## 🚀 项目创建和运行

### 1. 创建新项目
```bash
# 创建Flutter项目
flutter create my_app

# 进入项目目录
cd my_app

# 获取依赖
flutter pub get
```

### 2. 运行应用

#### 查看可用设备
```bash
flutter devices
```

#### 启动模拟器
```bash
# iOS模拟器
open -a Simulator

# Android模拟器
flutter emulators --launch Pixel-max
```

#### 运行应用
```bash
# 自动选择设备
flutter run

# 指定设备运行
flutter run -d chrome        # Web浏览器
flutter run -d macos         # macOS桌面
flutter run -d ios           # iOS模拟器
flutter run -d android       # Android模拟器

# 使用设备ID运行（推荐）
flutter run -d "设备ID"
```

### 3. 热重载和调试
应用运行时按以下键：
- `r` - 热重载（保持状态，更新UI）
- `R` - 热重启（重置状态）
- `q` - 退出应用
- `h` - 显示所有命令

## 📦 依赖管理

### 添加依赖
```bash
# 添加生产依赖
flutter pub add package_name

# 添加开发依赖
flutter pub add --dev package_name
```

### 更新依赖
```bash
flutter pub upgrade
flutter pub get
```

### 清理项目
```bash
flutter clean
flutter pub get
```

## 🏗️ 构建发布

### Android构建
```bash
# Debug版本
flutter build apk --debug

# Release版本
flutter build apk --release

# 分架构版本
flutter build apk --split-per-abi
```

### iOS构建
```bash
flutter build ios --release
```

### Web构建
```bash
flutter build web
```

## ❓ 常见问题解决

### 1. 设备未检测到
```bash
flutter devices --device-timeout 10
```

### 2. 构建失败
```bash
flutter clean
flutter pub get
flutter run
```

### 3. iOS证书问题
```bash
open ios/Runner.xcworkspace
# 在Xcode中配置证书
```

### 4. Android许可证问题
```bash
flutter doctor --android-licenses
```

## 🎯 开发流程总结

1. **环境搭建**: 安装Flutter SDK和开发工具
2. **项目创建**: `flutter create my_app`
3. **运行应用**: `flutter run -d chrome`
4. **修改代码**: 编辑 `lib/main.dart`
5. **热重载**: 按 `r` 键
6. **构建发布**: `flutter build apk`

## 📚 学习资源

- [Flutter官方文档](https://docs.flutter.dev/)
- [Flutter中文网](https://flutter.cn/)
- [Dart语言教程](https://dart.dev/guides)