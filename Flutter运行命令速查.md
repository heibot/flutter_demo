# Flutter 运行命令速查表

## 🚀 快速运行

### 基本运行命令
```bash
flutter run                    # 自动选择设备运行
flutter run -d chrome          # Web浏览器
flutter run -d macos           # macOS桌面
flutter run -d ios             # iOS模拟器
flutter run -d android         # Android模拟器
flutter run -d "设备ID"        # 使用设备ID运行
```

### 运行模式
```bash
flutter run                    # Debug模式（默认）
flutter run --profile          # Profile模式（性能分析）
flutter run --release          # Release模式（发布版本）
```

## 📱 设备管理

### 查看设备
```bash
flutter devices                # 查看所有可用设备
flutter devices --device-timeout 10  # 增加超时时间
```

### 模拟器管理
```bash
flutter emulators              # 查看可用模拟器
flutter emulators --launch Pixel-max  # 启动Android模拟器
open -a Simulator             # 启动iOS模拟器
```

## 🔥 运行时命令

应用运行时按以下键：
- `r` - 热重载（保持状态，更新UI）
- `R` - 热重启（重置状态）
- `q` - 退出应用
- `h` - 显示所有命令
- `d` - 分离（保持应用运行）
- `c` - 清屏

## 📦 依赖管理

```bash
flutter pub get                # 获取依赖
flutter pub add package_name   # 添加依赖
flutter pub upgrade            # 更新依赖
flutter pub cache clean        # 清理缓存
```

## 🏗️ 构建命令

### Android构建
```bash
flutter build apk --debug      # Debug APK
flutter build apk --release    # Release APK
flutter build apk --split-per-abi  # 分架构APK
flutter build appbundle        # AAB文件
```

### iOS构建
```bash
flutter build ios --release    # iOS应用
open ios/Runner.xcworkspace   # 在Xcode中打开
```

### Web构建
```bash
flutter build web              # Web应用
```

### macOS构建
```bash
flutter build macos --release  # macOS应用
```

## 🛠️ 开发工具

### 环境检查
```bash
flutter doctor                 # 检查环境
flutter doctor -v              # 详细检查
flutter doctor --android-licenses  # Android许可证
```

### 代码工具
```bash
flutter format .               # 格式化代码
flutter analyze                # 分析代码
flutter test                   # 运行测试
```

### 清理工具
```bash
flutter clean                  # 清理构建文件
flutter pub get                # 重新获取依赖
```

## 📁 项目管理

### 创建项目
```bash
flutter create my_app          # 创建项目
cd my_app                      # 进入项目
flutter pub get                # 获取依赖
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

## 🎯 常用工作流

### 1. 新项目启动
```bash
flutter create my_app
cd my_app
flutter pub get
flutter run -d chrome
```

### 2. 日常开发
```bash
flutter run -d chrome          # 启动应用
# 修改代码
# 按 'r' 热重载
```

### 3. 问题解决
```bash
flutter clean
flutter pub get
flutter run
```

### 4. 构建发布
```bash
flutter build apk --release    # Android
flutter build ios --release    # iOS
flutter build web              # Web
```

## 🔗 有用链接

- [Flutter文档](https://docs.flutter.dev/)
- [Dart文档](https://dart.dev/)
- [Flutter中文网](https://flutter.cn/)
- [Flutter GitHub](https://github.com/flutter/flutter)