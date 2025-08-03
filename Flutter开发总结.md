# Flutter 开发总结

## 🎯 环境搭建

### 必需工具
1. **Flutter SDK** - 核心开发框架
2. **Xcode** - iOS开发必需
3. **Android Studio** - Android开发必需
4. **VS Code** - 推荐编辑器
5. **CocoaPods** - iOS依赖管理

### 安装命令
```bash
# 安装Flutter
brew install flutter

# 安装CocoaPods
brew install cocoapods

# 检查环境
flutter doctor
```

## 🚀 项目运行

### 创建项目
```bash
flutter create my_app
cd my_app
flutter pub get
```

### 运行应用
```bash
# 查看设备
flutter devices

# 运行应用
flutter run -d chrome        # Web浏览器
flutter run -d macos         # macOS桌面
flutter run -d ios           # iOS模拟器
flutter run -d android       # Android模拟器
flutter run -d "设备ID"      # 使用设备ID
```

### 热重载
- `r` - 热重载
- `R` - 热重启
- `q` - 退出

## 📦 依赖管理

```bash
flutter pub add package_name    # 添加依赖
flutter pub upgrade            # 更新依赖
flutter pub get                # 获取依赖
flutter clean                  # 清理项目
```

## 🏗️ 构建发布

```bash
# Android
flutter build apk --release
flutter build appbundle

# iOS
flutter build ios --release

# Web
flutter build web
```

## 🛠️ 开发工具

```bash
flutter format .               # 格式化代码
flutter analyze                # 分析代码
flutter test                   # 运行测试
```

## ❓ 常见问题

### 设备未检测
```bash
flutter devices --device-timeout 10
```

### 构建失败
```bash
flutter clean
flutter pub get
flutter run
```

### iOS证书问题
```bash
open ios/Runner.xcworkspace
```

## 📚 学习资源

- [Flutter官方文档](https://docs.flutter.dev/)
- [Flutter中文网](https://flutter.cn/)
- [Dart语言教程](https://dart.dev/guides)

## 🎉 开发流程

1. **环境搭建** - 安装Flutter和相关工具
2. **项目创建** - `flutter create my_app`
3. **运行应用** - `flutter run -d chrome`
4. **修改代码** - 编辑 `lib/main.dart`
5. **热重载** - 按 `r` 键
6. **构建发布** - `flutter build apk`

## 🎯 快速参考

### 常用命令
```bash
flutter doctor                 # 检查环境
flutter devices                # 查看设备
flutter emulators              # 查看模拟器
flutter run                    # 运行应用
flutter build apk              # 构建Android
flutter build ios              # 构建iOS
flutter build web              # 构建Web
```

### 项目结构
```
my_app/
├── lib/main.dart              # 主文件
├── pubspec.yaml               # 依赖配置
├── android/                   # Android配置
├── ios/                       # iOS配置
└── web/                       # Web配置
```

祝你Flutter开发愉快！🚀