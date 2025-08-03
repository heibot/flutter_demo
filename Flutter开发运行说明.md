# Flutter 开发运行说明

## 🎯 快速开始

### 1. 检查Flutter环境
```bash
flutter doctor
```

### 2. 查看可用设备
```bash
flutter devices
```

### 3. 运行应用
```bash
# 进入项目目录
cd /Users/yuanjun/coding/github/app/flutter_demo

# 运行应用（选择以下任一方式）
flutter run -d chrome        # Web浏览器
flutter run -d macos         # macOS桌面
flutter run -d ios           # iOS模拟器
flutter run -d android       # Android模拟器
```

## 📱 设备运行指南

### iOS模拟器运行
```bash
# 1. 启动iOS模拟器
open -a Simulator

# 2. 查看可用设备
flutter devices

# 3. 使用设备ID运行（推荐）
flutter run -d "设备ID"

# 4. 或者直接运行
flutter run -d ios
```

### Android模拟器运行
```bash
# 1. 启动Android Studio
open -a "Android Studio"

# 2. 在Android Studio中启动模拟器
# 或者使用命令行：
cd flutter_demo
flutter emulators --launch Pixel-max
flutter run -d Pixel-max
```

### Web浏览器运行
```bash
flutter run -d chrome
```

### macOS桌面应用
```bash
flutter run -d macos
```

## 🔧 环境检查

### 检查Flutter环境
```bash
flutter doctor
```

### 检查可用设备
```bash
flutter devices
```

### 检查可用模拟器
```bash
flutter emulators
```

## 🛠️ 常见问题解决

### 1. 找不到设备
```bash
# 增加设备检测超时时间
flutter devices --device-timeout 10
```

### 2. 模拟器启动失败
```bash
# 手动启动iOS模拟器
open -a Simulator

# 手动启动Android Studio
open -a "Android Studio"
```

### 3. 构建失败
```bash
# 清理项目
flutter clean

# 重新获取依赖
flutter pub get

# 重新运行
flutter run
```

### 4. 权限问题
```bash
# 确保在正确的目录
pwd
# 应该显示: /path/to/flutter_demo

# 检查文件权限
ls -la
```

## 📋 运行步骤总结

### 最简单的运行方式：

1. **打开终端**
2. **进入项目目录**：
   ```bash
   cd /Users/yuanjun/coding/github/app/flutter_demo
   ```
3. **运行应用**：
   ```bash
   # 选择以下任一方式：
   flutter run -d chrome      # Web浏览器
   flutter run -d macos       # macOS桌面应用
   flutter run -d apple_ios_simulator  # iOS模拟器
   ```

### 如果遇到问题：

1. **检查环境**：`flutter doctor`
2. **检查设备**：`flutter devices`
3. **清理项目**：`flutter clean && flutter pub get`
4. **重新运行**：`flutter run`

## 🎯 推荐运行顺序

1. **首先尝试Web浏览器**（最简单）：
   ```bash
   flutter run -d chrome
   ```

2. **然后尝试macOS桌面应用**：
   ```bash
   flutter run -d macos
   ```

3. **最后尝试iOS模拟器**：
   ```bash
   open -a Simulator
   flutter run -d apple_ios_simulator
   ```

## 📞 获取帮助

如果遇到问题，可以：
1. 查看 `使用指南.md` 文件
2. 运行 `flutter doctor` 检查环境
3. 查看Flutter官方文档
4. 在Flutter社区寻求帮助

祝你运行愉快！🎉