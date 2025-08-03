# Flutter 开发最佳实践

## 📁 项目结构

### 推荐的项目结构
```
lib/
├── main.dart                  # 应用入口
├── screens/                   # 页面
│   ├── home_screen.dart
│   ├── login_screen.dart
│   └── detail_screen.dart
├── widgets/                   # 可复用组件
│   ├── custom_button.dart
│   ├── custom_card.dart
│   └── loading_widget.dart
├── models/                    # 数据模型
│   ├── user.dart
│   ├── product.dart
│   └── api_response.dart
├── services/                  # 服务层
│   ├── api_service.dart
│   ├── storage_service.dart
│   └── auth_service.dart
├── utils/                     # 工具类
│   ├── constants.dart
│   ├── helpers.dart
│   └── validators.dart
├── providers/                 # 状态管理
│   ├── app_provider.dart
│   └── user_provider.dart
└── themes/                    # 主题配置
    ├── app_theme.dart
    └── colors.dart
```

## 🏷️ 命名规范

### 文件命名
- **文件名**: snake_case.dart
- **目录名**: snake_case
- **测试文件**: test_name_test.dart

### 代码命名
- **类名**: PascalCase
- **变量名**: camelCase
- **常量名**: UPPER_SNAKE_CASE
- **私有成员**: _camelCase
- **包名**: lowercase_with_underscores

### 示例
```dart
// 文件名: user_profile_screen.dart
class UserProfileScreen extends StatefulWidget {
  final String userId;
  static const String ROUTE_NAME = '/user-profile';
  
  const UserProfileScreen({Key? key, required this.userId}) : super(key: key);
  
  @override
  _UserProfileScreenState createState() => _UserProfileScreenState();
}

class _UserProfileScreenState extends State<UserProfileScreen> {
  String _userName = '';
  static const double _padding = 16.0;
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      // ...
    );
  }
}
```

## 🎨 代码风格

### 导入顺序
```dart
// 1. Dart SDK导入
import 'dart:async';
import 'dart:io';

// 2. Flutter导入
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

// 3. 第三方包导入
import 'package:http/http.dart' as http;
import 'package:provider/provider.dart';

// 4. 本地导入
import '../models/user.dart';
import '../services/api_service.dart';
import '../widgets/custom_button.dart';
```

### 代码格式化
```bash
# 格式化代码
flutter format .

# 分析代码
flutter analyze

# 运行测试
flutter test
```

## ⚡ 性能优化

### 1. 使用const构造函数
```dart
// 好的做法
const Text('Hello World')
const SizedBox(height: 16)

// 避免
Text('Hello World')
SizedBox(height: 16)
```

### 2. 避免不必要的重建
```dart
// 使用StatelessWidget
class MyWidget extends StatelessWidget {
  final String title;
  
  const MyWidget({Key? key, required this.title}) : super(key: key);
  
  @override
  Widget build(BuildContext context) {
    return Text(title);
  }
}
```

### 3. 使用ListView.builder
```dart
// 好的做法 - 只渲染可见项
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    return ListTile(title: Text(items[index]));
  },
)

// 避免 - 渲染所有项
ListView(
  children: items.map((item) => ListTile(title: Text(item))).toList(),
)
```

### 4. 使用RepaintBoundary
```dart
RepaintBoundary(
  child: MyExpensiveWidget(),
)
```

## 🔄 状态管理

### 简单应用 - setState
```dart
class CounterScreen extends StatefulWidget {
  @override
  _CounterScreenState createState() => _CounterScreenState();
}

class _CounterScreenState extends State<CounterScreen> {
  int _count = 0;
  
  void _increment() {
    setState(() {
      _count++;
    });
  }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Text('Count: $_count'),
      floatingActionButton: FloatingActionButton(
        onPressed: _increment,
        child: Icon(Icons.add),
      ),
    );
  }
}
```

### 中等应用 - Provider
```dart
// 创建Provider
class CounterProvider extends ChangeNotifier {
  int _count = 0;
  
  int get count => _count;
  
  void increment() {
    _count++;
    notifyListeners();
  }
}

// 使用Provider
class CounterScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Consumer<CounterProvider>(
        builder: (context, counter, child) {
          return Text('Count: ${counter.count}');
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          context.read<CounterProvider>().increment();
        },
        child: Icon(Icons.add),
      ),
    );
  }
}
```

## 🛡️ 错误处理

### 异常处理
```dart
try {
  final result = await apiService.fetchData();
  // 处理成功结果
} catch (e) {
  // 处理错误
  print('Error: $e');
  // 显示错误信息给用户
}
```

### 空安全
```dart
// 使用空安全
String? nullableString;
String nonNullableString = 'Hello';

// 安全访问
final length = nullableString?.length ?? 0;
final upperCase = nullableString?.toUpperCase() ?? '';

// 断言非空
final length = nullableString!.length; // 谨慎使用
```

## 📱 平台适配

### 平台检测
```dart
import 'dart:io';

if (Platform.isIOS) {
  // iOS特定代码
} else if (Platform.isAndroid) {
  // Android特定代码
}
```

### 平台特定UI
```dart
Widget build(BuildContext context) {
  return Platform.isIOS
      ? CupertinoButton(
          onPressed: onPressed,
          child: Text('iOS Button'),
        )
      : ElevatedButton(
          onPressed: onPressed,
          child: Text('Android Button'),
        );
}
```

## 🧪 测试

### 单元测试
```dart
// test/counter_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:my_app/services/counter_service.dart';

void main() {
  group('CounterService', () {
    test('should increment counter', () {
      final service = CounterService();
      expect(service.count, 0);
      
      service.increment();
      expect(service.count, 1);
    });
  });
}
```

### Widget测试
```dart
// test/widget_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:my_app/main.dart';

void main() {
  testWidgets('Counter increments smoke test', (WidgetTester tester) async {
    await tester.pumpWidget(MyApp());
    
    expect(find.text('0'), findsOneWidget);
    expect(find.text('1'), findsNothing);
    
    await tester.tap(find.byIcon(Icons.add));
    await tester.pump();
    
    expect(find.text('0'), findsNothing);
    expect(find.text('1'), findsOneWidget);
  });
}
```

## 📦 依赖管理

### pubspec.yaml最佳实践
```yaml
name: my_app
description: A new Flutter project.
publish_to: 'none'
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'
  flutter: ">=3.0.0"

dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.2
  http: ^1.1.0
  provider: ^6.0.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^2.0.0

flutter:
  uses-material-design: true
  assets:
    - assets/images/
    - assets/icons/
```

## 🚀 发布准备

### 版本管理
```yaml
# pubspec.yaml
version: 1.0.0+1  # 版本号+构建号
```

### 构建优化
```bash
# 分析构建大小
flutter build apk --analyze-size

# 构建发布版本
flutter build apk --release
flutter build ios --release
```

### 代码签名
- **Android**: 配置keystore
- **iOS**: 在Xcode中配置证书和描述文件

## 📚 学习资源

- [Flutter官方文档](https://docs.flutter.dev/)
- [Flutter Cookbook](https://docs.flutter.dev/cookbook)
- [Flutter中文网](https://flutter.cn/)
- [Dart语言教程](https://dart.dev/guides)

## 🎯 总结

遵循这些最佳实践可以：
1. 提高代码可读性和可维护性
2. 优化应用性能
3. 减少bug和错误
4. 提高开发效率
5. 便于团队协作

记住：**实践是最好的老师**，多写代码，多尝试，你很快就能掌握Flutter开发！