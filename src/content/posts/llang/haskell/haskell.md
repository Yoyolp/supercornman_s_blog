---
title: Haskell
published: 2026-08-24
description: "Haskell 的一些笔记"
tags: ["haskell"]
category: language
draft: false
---


## 什么是 Haskell

相较于 Java, C/C++ 等命令式的语言，即类似于图灵机那种线性执行方式， Hasekll 则更接近 lambda 演算的延续， 从这个语言的如下几个特性可以看出。

+ 纯(Pure) : Lambda 演算里没有“副作用”，Haskell 强行剔除了所有赋值和 IO 隐式操作。
+ 惰性(Lazy) : Lambda 演算在规约的时候，有“正常序”和“应用序”之分。Haskell 采用的“按需调用（Call-by-need）”.

因此在某种意义上来说 除开 Haskell 中本身一些对于 IO，系统底层进行的操作以外，整个程序可以被视为一个数学函数，具有确定性。

因此，像是 IO 操作等会带来不确定的类型会被类型系统分割处理, 同样依赖于不确定的状态变化的循环(LOOP) 在Haskell中也是不存在的。

以下是这个语言的hello world

```haskell
main :: IO()
main = putStrLn "Hello"
```


## 函数柯里化

在Haskell 中绝大多是函数都是柯里化,  而函数柯里化 就是把一个 接受多个参数 的函数，变成 接受一个参数 的函数，并且这个新函数会返回一个函数来处理剩余的参数。

像是如下代码

```haskell
add :: Int -> Int -> Int
add x y = x + y
```


add 接收两个函数， 但是由于 lambda 实际只支持一个函数， 也就是说这个定义等价于

```haskell
add :: Int -> (Int -> Int)
add x y = x + y
```
haskell 通过传入 参数 x 首先会返回一个 接受一个Int返回Int的函数，再将 y 当作参数 传入这个函数



## 列表与元组
列表 必须装相同类型的元素; 元组可以转不同类型
```haskell

-- 列表
nums = [1, 2, 3, 4]
chars = ['a', 'b', 'c']
-- 列表拼接：用 ++
bigger = [1,2] ++ [3,4]   -- 结果 [1,2,3,4]
-- 头部插入：用 :
head_insert = 0 : [1,2,3] -- 结果 [0,1,2,3]

-- 元组（可以容纳不同类型）
person = ("Alice", 25, True)  -- 类型是 (String, Int, Bool)
first_name = fst (1, "hello") -- 只能用于二元组，返回 1

```

### 列表推导式

```haskell
-- 生成 [2, 4, 6, 8, 10  x 取 1 - 5 返回 x * 2]
evens = [x * 2 | x <- [1..5]]

-- 带条件： 只取偶数: (返回: [4, 8, 12])
filtered = [ x | x <- [1..10], x `mod` 2 == 0]
```

## 模式匹配 (代替 if-else)
在 Haskell 中几乎没有 if-else 链， 而是使用模式匹配和哨兵(Guards)

### 模式匹配(按形状拆解数据)

```haskell

factorial :: Int -> Int
factorial 0 = 1     -- 如果参数是 0
factorial n = n *  factorial (n - 1)  -- 如果参数是别的数


-- 匹配列表结构
headOfList :: [a] -> a      --  a 是 泛型列表
headOfList (x: _) = x       --  只取第一个元素(_ 表示忽略剩余)
headOfList  [] = error "空列表" 
```

### 哨兵类似分段函数 使用 `|` 表示条件

```haskell

scoreGrade :: Int -> String
scoreGrade score
    | score >= 90 = "A"
    | score >= 80 = "B"
    | score >= 70 = "C"
    | otherwise   = "F"    -- otherwise 就是 True

```


## Where 与 Let 局部变量
为了代码简洁， 可以在函数内部定义临时变量

```haskell
-- where 放在函数体末尾
calculate bmi weight height
    | bmi < 18.5 = "瘦"
    | otherwise  = "正常"
    where bmi = weight / (height ^ 2)  -- ^ 是指数运算

-- let ... in ... 放在表达式内部（可嵌套）
circleArea r = 
    let pi = 3.14159
        area = pi * r * r
    in area
```


## 高阶函数与 `$` 运算符
Haskell 的函数可以接受函数作为参数， 也可以返回函数
```haskell
-- map: 对列表每个元素应用函数
squareList = map (\x -> x * x) [1,2,3,4]  -- 返回 [1,4,9,16]
-- (\x -> ...) 是匿名函数（Lambda）

-- filter: 过滤
onlyEvens = filter (\x -> x `mod` 2 == 0) [1..10] -- 返回 [2,4,6,8,10]

-- $ 符号（函数应用符）：改变优先级，减少括号
-- 正常写法：f (g (h x))
-- 用 $ 写：f $ g $ h x  （意思是先算右边的，把结果给左边）
result = sum $ map (*2) [1..5]  -- 相当于 sum (map (*2) [1..5])
```


## I/O 与 Do 语法块
Haskell 通过 Monad 来处理副作用(如键盘输入， 屏幕输出), 使用 do 块来编排这些动作

```haskell

main :: IO ()
main = do
    putStrLn "请输入你的名字:"      -- 打印
    name <- getLine               -- 读取输入，绑定到 name
    putStrLn ("你好, " ++ name ++ "!")  
    -- 注意：name 是 String，可以用 ++ 拼接
```

