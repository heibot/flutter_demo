# Flutter 学习 Demo

这是一个Flutter学习示例项目，展示了基本的UI组件和交互功能。

## 项目功能

这个demo应用包含以下功能模块：

### 1. 计数器示例
- 显示当前计数值
- 增加/减少按钮
- 演示状态管理和setState()的使用

### 2. 下拉选择器
- 从预设选项中选择
- 实时显示当前选择
- 演示下拉菜单组件

### 3. 开关和滑块
- 开关组件：开启/关闭状态切换
- 滑块组件：数值范围选择
- 实时显示当前值

### 4. 按钮示例
- 普通按钮 (ElevatedButton)
- 轮廓按钮 (OutlinedButton)
- 文本按钮 (TextButton)
- 点击显示SnackBar提示

### 5. 对话框
- 点击右上角信息图标显示关于对话框
- 演示AlertDialog的使用

## 运行项目

### 前提条件
确保你已经安装了Flutter开发环境：
```bash
flutter doctor
```

### 运行步骤
1. 进入项目目录：
```bash
cd flutter_demo
```

2. 获取依赖：
```bash
flutter pub get
```

3. 运行应用：
```bash
# 在模拟器或真机上运行
flutter run

# 指定平台运行
flutter run -d ios     # iOS模拟器
flutter run -d android # Android模拟器
```

## 构建发布版本

### Android APK
```bash
# 构建debug版本
flutter build apk --debug

# 构建release版本
flutter build apk --release

# 构建分架构版本
flutter build apk --split-per-abi
```

### iOS应用
```bash
# 构建iOS应用
flutter build ios --release
```

## 项目结构

```
flutter_demo/
├── lib/
│   └── main.dart          # 主应用文件
├── android/               # Android平台配置
├── ios/                   # iOS平台配置
├── web/                   # Web平台配置
├── pubspec.yaml           # 项目依赖配置
└── README.md              # 项目说明
```

## 学习要点

这个demo展示了以下Flutter核心概念：

1. **Widget树结构**：StatelessWidget和StatefulWidget的使用
2. **状态管理**：使用setState()更新UI
3. **布局组件**：Column、Row、Card、Padding等
4. **交互组件**：Button、Switch、Slider、DropdownButton等
5. **导航和对话框**：AlertDialog、SnackBar的使用
6. **主题和样式**：Material Design主题配置

## 下一步学习建议

1. 学习Flutter官方文档：https://docs.flutter.dev/
2. 尝试修改现有组件，观察UI变化
3. 添加新的页面和导航功能
4. 学习状态管理库（如Provider、Bloc）
5. 集成第三方包和API调用

## 常见问题

### 1. 运行失败
确保Flutter环境配置正确：
```bash
flutter doctor
```

### 2. 模拟器问题
- iOS：确保Xcode已安装并配置
- Android：确保Android Studio和模拟器已配置

### 3. 依赖问题
如果遇到依赖问题，尝试：
```bash
flutter clean
flutter pub get
```

## 贡献

欢迎提交Issue和Pull Request来改进这个demo项目！
