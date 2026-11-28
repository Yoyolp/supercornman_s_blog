---
title: Dart01
published: 2026-11-28
tags: ["Flutter"]
category: language
draft: true
---

## 什么是 Dart

> Dart 是 Google 开发的一门现代化编程语言，主要用于构建高性能、跨平台的应用程序。
> Dart 支持面向对象、函数式编程等多种编程范式，可以运行在浏览器、服务器、移动端以及桌面平台。
> Dart 是 Flutter 框架的核心语言，通过 Dart 可以快速开发 Android、iOS、Web 和桌面应用。
> 本教程基于 Dart 3.x 版本测试，适合零基础开发者学习 Dart 编程。

## Flutter 与 Dart

Flutter 是 Google 推出的跨平台 UI 开发框架，而 Dart 是 Flutter 使用的开发语言。
通过 Flutter + Dart，开发者可以使用一套代码快速构建多个平台的应用。

+    Android 应用
+    iOS 应用
+    Web 应用
+    Windows 应用
+    macOS 应用
+    Linux 应用


## 第一个实例

```dart
void main() {
    print('hello world!');
}
```

`main` 是程序的入口函数声明， Dart 程序永远从 main 开始执行

基本数据类型

| 类型| 说明 | 示例|
|:-|:-|:-|
|String| 文本字符串| ‘str1', "Hello" 注意：字符串内容本身含有单引号时，用双引号包裹更方便，省去转义。Dart 社区约定优先使用单引号 |
|int | ~ |  ~ |
|double| ~ | ~ |
|bool| ~ | ~  |

Dart 支持使用 var 自动推断类型
```dart
void main() {
  var name = 'H';    // 推断为 String
  var age = 25;           // 推断为 int
  var height = 1.68;      // 推断为 double
  var isStudent = true;   // 推断为 bool

  print(name);
  print(age);
}

```

var 推断的类型在编译器就已经确定，之后不能赋值为其他类型

Dart 的书写规范

+ 缩进使用2空格
+ 变量和函数名字使用小驼峰
+ 类名使用大驼峰
+ 常量使用小驼峰
+ 可以使用 `dart format .` 进行自动格式化

## 字符串插值特性

```dart
void main() {
  // 字符串可以用单引号或双引号
  String singleQuoted = 'Hello';
  String doubleQuoted = "World";

  // 多行字符串：使用三个引号
  String multiLine = '''
  这是第一行
  这是第二行
  这是第三行 - RUNOOB
  ''';

  // 字符串插值：使用 $变量名 或 ${表达式}
  String site = 'RUNOOB';
  int years = 10;

  // $变量名：直接引用变量
  print('欢迎来到 $site');

  // ${表达式}：嵌入复杂表达式
  print('$site 已经陪伴我们 ${years + 1} 年了');

  // 转义字符
  print('换行符: 第一行\n第二行');
  print('制表符: 列1\t列2');
}
```

常用方法

```dart

void main() {
  String text = '  Hello, RUNOOB!  ';

  // 去除首尾空格
  print('trim: [${text.trim()}]');

  // 转大写 / 转小写
  print('大写: ${text.toUpperCase()}');
  print('小写: ${text.toLowerCase()}');

  // 是否包含某个子串
  print('包含 RUNOOB? ${text.contains('RUNOOB')}');

  // 是否以某字符串开头/结尾
  print('以空格开头? ${text.startsWith(' ')}');
  print('以!结尾? ${text.trim().endsWith('!')}');

  // 字符串替换
  print('替换: ${text.replaceAll('RUNOOB', 'DART')}');

  // 字符串分割
  String csv = 'Dart,Flutter,Google';
  List<String> items = csv.split(',');
  print('分割结果: $items');

  // 字符串拼接
  print('拼接: ' + 'Hello' + ', ' + 'World');
}
```

## 空值操作


它的核心思想是：默认情况下，所有变量都不能为 null，除非你明确声明。在类型后面加 ? 表示该变量可以为 null。

| 操作符|说明 | 示例|
|:-|:-|:-|
|?? |如果左值为null，使用右赋值|name??'默认名'|
|??=|如果变量为 null，则赋值为右侧|name ??= '默认名'|
|?.|安全访问：对象为 null 时跳过调用|user?.name|
|!|断言非 null（谨慎使用）|name!|


## switch 表达式

```dart
void main() {
  String day = '星期三';

  // switch 表达式：直接返回值
  String mood = switch (day) {
    '星期一' => '有点困',
    '星期二' => '开始适应',
    '星期三' => '干劲十足',
    '星期四' => '期待周末',
    '星期五' => '心情愉悦',
    '星期六' || '星期日' => '自由自在',
    _ => '未知'  // _ 是通配符，相当于 default
  };

  print('RUNOOB 心情: $mood');
}
```
当然也支持传统 switch case 的形式


## Dart 集合类型

集合是用来存放多个数据的数据结构。

Dart 内置了三种核心集合类型：List（列表）、Set（集合）和 Map（映射），本章将逐一介绍它们的用法。

### 有序列表

```dart
void main() {
  // 使用字面量创建 List
  List<String> sites = ['RUNOOB', 'Google', 'GitHub'];
  print('网站列表: $sites');

  // 类型推断（省略泛型）
  var numbers = [1, 2, 3, 4, 5];
  print('数字列表: $numbers');

  // 创建空列表
  var emptyList = <String>[];

  // 使用 List.filled 创建固定长度的列表
  var zeros = List.filled(3, 0);  // [0, 0, 0]
  print('填充列表: $zeros');

  // 使用 List.generate 生成列表
  var squares = List.generate(5, (i) => i * i);
  print('平方数列表: $squares');
}
```
支持  map、where、reduce 

### Set 集合

```dart
void main() {
  // 创建 Set（元素自动去重）
  Set<String> tags = {'Dart', 'Flutter', 'Dart', 'RUNOOB'};
  print('标签集合: $tags');  // {Dart, Flutter, RUNOOB}，重复的 Dart 被去掉了
  print('标签数量: ${tags.length}');  // 3

  // 添加元素
  tags.add('Google');
  tags.add('Dart');  // Dart 已存在，不会重复添加
  print('添加后: $tags');

  // 删除元素
  tags.remove('Google');
  print('删除后: $tags');

  // 检查是否包含
  print('包含 RUNOOB? ${tags.contains('RUNOOB')}');

  // 集合运算
  var setA = {1, 2, 3, 4};
  var setB = {3, 4, 5, 6};

  print('交集: ${setA.intersection(setB)}');  // {3, 4}
  print('并集: ${setA.union(setB)}');          // {1, 2, 3, 4, 5, 6}
  print('差集: ${setA.difference(setB)}');     // {1, 2}
}
```

### Map 键值对映射

```dart
void main() {
  // 使用字面量创建 Map
  Map<String, String> siteInfo = {
    'name': 'RUNOOB',
    'url': 'https://www.runoob.com',
    'type': '编程教程',
  };

  // 通过键访问值
  print('站点名称: ${siteInfo['name']}');
  print('站点 URL: ${siteInfo['url']}');

  // 访问不存在的键返回 null
  print('描述: ${siteInfo['description']}');  // null

  // 添加/修改键值对
  siteInfo['language'] = '中文';
  siteInfo['name'] = 'RUNOOB.COM';  // 修改已有键的值
  print('更新后: $siteInfo');

  // 获取所有键和所有值
  print('所有键: ${siteInfo.keys}');
  print('所有值: ${siteInfo.values}');

  // 检查键是否存在
  print('有 url 键? ${siteInfo.containsKey('url')}');
  print('有 desc 键? ${siteInfo.containsKey('desc')}');
}
```
> Map 的键可以是任何类型（String、int 等），但必须保证键的相等性有意义。使用自定义对象作为键时，需要确保正确实现了 == 和 hashCode。


### 展开运算符 ... 与 ...?

展开运算符可以将一个集合的元素"展开"到另一个集合中。


```dart
void main() {
  var basics = ['Dart', 'Flutter'];
  var advanced = ['异步编程', '状态管理'];

  // ... 展开运算符：将另一个集合的元素插入
  var allCourses = ['RUNOOB 入门', ...basics, ...advanced];
  print('所有课程: $allCourses');

  // ...? 空安全展开：如果集合为 null，则跳过
  List<String>? optionalList;  // 可能为 null
  var safeList = ['第一项', ...?optionalList];
  print('安全展开: $safeList');  // 只有第一项

  optionalList = ['额外内容'];
  safeList = ['第一项', ...?optionalList];
  print('有值展开: $safeList');
}
```
> 所有课程: [RUNOOB 入门, Dart, Flutter, 异步编程, 状态管理]

> 安全展开: [第一项]

> 有值展开: [第一项, 额外内容]

### 集合中的 if 和 for

```dart
void main() {
  bool showAdmin = true;

  // 集合中的 if：根据条件决定是否包含元素
  var menuItems = [
    '首页',
    '教程',
    if (showAdmin) '管理后台',  // 条件为 true 时才加入
    '关于',
  ];
  print('菜单: $menuItems');

  // 集合中的 for：从另一个集合生成元素
  var numbers = [1, 2, 3];
  var doubled = [
    for (var n in numbers) n * 2,  // 遍历生成新元素
  ];
  print('翻倍: $doubled');

  // if + for 可以组合使用
  var tags = ['Dart', 'Flutter'];
  var links = [
    'RUNOOB 首页',
    for (var tag in tags) 'https://runoob.com/$tag',
  ];
  print('链接: $links');
}
```

