# Python 知识点汇总

> 来源：图片中打勾/标注的 Python 复习重点。

## 1. 模块导入

### `from 模块 import 对象 [as 别名]`

只导入指定对象，之后可以直接使用对象名，不需要再写模块名前缀。

```python
from math import sin
sin(3)

from math import sin as f
f(3)

from os.path import isfile
isfile(r"C:\Windows\notepad.exe")
```

### `from 模块 import *`

一次导入模块中允许被导入的所有对象，一般由模块中的 `__all__` 控制。

```python
from math import *
gcd(36, 18)
pi
e
log2(8)
log10(100)
radians(180)
```

注意：`import *` 容易造成命名冲突，平时写程序不推荐滥用。

## 2. 运算符

### 算术运算符

| 运算符 | 含义 | 重点 |
|---|---|---|
| `+` | 加法/序列连接 | 可连接列表、元组、字符串；字符串不能直接和数字相加 |
| `*` | 乘法/序列重复 | 列表、元组、字符串可与整数相乘 |
| `/` | 真除法 | 结果通常是浮点数 |
| `//` | 整除 | 向下取整 |
| `%` | 求余 | 余数符号与除数一致 |
| `**` | 幂运算 | 等价于 `pow()`，连续幂从右向左计算 |

```python
[1, 2, 3] + [4, 5, 6]      # [1, 2, 3, 4, 5, 6]
"abcd" + "1234"            # "abcd1234"
True + 3                   # 4
False + 3                  # 3

3 / 2                      # 1.5
15 // 4                    # 3
15.0 // 4                  # 3.0
-13 // 4                   # -4

789 % 23                   # 7
-17 % 4                    # 3

3 ** 2                     # 9
pow(3, 2, 8)               # 1，等价于 (3 ** 2) % 8
9 ** 0.5                   # 3.0
```

关系：`a == (a // b) * b + a % b`

### 关系运算符

Python 支持链式比较：

```python
1 < 3 < 5                  # True，等价于 1 < 3 and 3 < 5
```

序列比较按对应位置逐个比较：

```python
"Hello" > "World"          # False
[1, 2, 3] < [1, 2, 4]      # True
```

集合比较表示包含关系：

```python
{1, 2, 3} == {3, 2, 1}     # True，集合无序
{1, 2, 3} < {1, 2, 3, 4}   # True，真子集
```

### 成员测试和同一性测试

```python
3 in [1, 2, 3]             # True
3 not in [1, 2, 3]         # False

a is b                     # 判断是否引用同一个对象
a == b                     # 判断值是否相等
```

### 逻辑运算符

`and`、`or` 有短路求值特性。

```python
3 > 5 and a > 3            # False，后面的 a > 3 不会执行
3 > 5 or a > 3             # NameError，需要计算后半部分
3 < 5 or a > 3             # True，后面的 a > 3 不会执行

3 and 5                    # 5
3 and 5 > 2                # True
3 not in [1, 2, 3]         # False
3 is not 5                 # True
not 3                      # False
not 0                      # True
```

注意：`and` / `or` 不一定返回布尔值，可能返回某个表达式本身；`not` 一定返回 `True` 或 `False`。

## 3. 类型转换与内置函数

### 进制转换

```python
bin(555)                   # '0b1000101011'
oct(555)                   # '0o1053'
hex(555)                   # '0x22b'
```

### `int()`

`int()` 可把整数、浮点数、分数或合法数字字符串转换为整数。

```python
int(-3.2)                  # -3，直接截断小数部分
int("0x22b", 16)           # 555
int("22b", 16)             # 555
int(bin(54321), 2)         # 54321
int("0b111", 0)            # 7，base=0 表示自动识别前缀
int("111", 6)              # 43
```

注意：非十进制字符串必须指定进制，或者使用 `base=0` 自动识别。

### `float()`

```python
float(3)                   # 3.0
float("3.5")               # 3.5
float("inf")               # inf
```

### 常用内置函数

| 函数 | 用法 |
|---|---|
| `abs(x)` | 绝对值 |
| `all(iterable)` | 所有元素为真则返回 `True`，空可迭代对象返回 `True` |
| `any(iterable)` | 任一元素为真则返回 `True`，空可迭代对象返回 `False` |
| `len(x)` | 元素个数 |
| `max(x)` | 最大值 |
| `min(x)` | 最小值 |
| `sum(x)` | 求和 |
| `zip(a, b)` | 把多个可迭代对象对应位置元素打包 |
| `enumerate(x)` | 生成 `(索引, 元素)` |

```python
x = list(range(11))
all(x)                     # False，因为有 0
any(x)                     # True
max(x)                     # 10
min(x)                     # 0
sum(x)                     # 55
len(x)                     # 11
list(zip(["a", "b", "c"], [1, 2]))  # [('a', 1), ('b', 2)]
```

## 4. 排序、逆序、枚举、映射

### `sorted()` 与 `reversed()`

`sorted()` 返回新列表，不改变原对象；`reversed()` 返回反向迭代器。

```python
x = list(range(11))
sorted(x)
sorted(x, key=lambda item: len(str(item)), reverse=True)
sorted(x, key=str)
list(reversed(x))
```

`key` 可指定排序规则，`reverse=True` 表示降序。

```python
x = ["aaaa", "bc", "d", "b", "ba"]
sorted(x, key=lambda item: (len(item), item))
# ['b', 'd', 'ba', 'bc', 'aaaa']
```

### `enumerate()`

返回可迭代的 `enumerate` 对象，每个元素是 `(索引, 值)`。

```python
list(enumerate("abcd"))
# [(0, 'a'), (1, 'b'), (2, 'c'), (3, 'd')]

for item in enumerate(range(5), 6):
    print(item, end=",")
# (6, 0),(7, 1),(8, 2),(9, 3),(10, 4),
```

### `map()`、`filter()`、`reduce()`

`map()`、`filter()` 是常用函数式编程工具；`reduce()` 在 Python 3 中不再是内置函数，需要导入。

```python
from functools import reduce

list(map(lambda x: x + 10, [1, 2, 3]))
list(filter(lambda x: x > 0, [-1, 2, 0, 3]))
```

## 5. 列表

### 添加元素

```python
x = [1, 2, 3]
x.append(4)                # 尾部追加一个元素
x.insert(0, 0)             # 指定位置插入
x.extend([5, 6, 7])        # 尾部追加多个元素
# [0, 1, 2, 3, 4, 5, 6, 7]
```

`append()`、`insert()`、`extend()` 都是原地操作，不改变列表对象的内存地址。

### 删除元素

```python
x.pop()                    # 删除并返回最后一个元素
x.pop(index)               # 删除并返回指定位置元素
x.remove(value)            # 删除第一个值为 value 的元素
x.clear()                  # 清空列表
del x[index]               # 删除指定位置元素
```

易错点：

- `pop()` 对空列表会抛异常。
- `pop(index)` 索引不存在会抛 `IndexError`。
- `remove(value)` 值不存在会抛 `ValueError`。

### `sort()` 和 `reverse()`

```python
x.sort()                   # 原地升序排序
x.sort(key=str)            # 按字符串形式排序
x.sort(key=lambda item: len(str(item)), reverse=True)
x.reverse()                # 原地逆序
```

`sort()` 和 `reverse()` 都是原地操作，没有返回值。若不想改变原列表，用 `sorted()` 和 `reversed()`。

### `copy()`

`list.copy()` 返回浅复制。

```python
x = [1, 2, [3, 4]]
y = x.copy()
```

浅复制会复制外层列表，但内部可变对象仍共享引用。

## 6. 切片

格式：

```python
序列[start:stop:step]
```

含义：

- `start`：开始位置，默认 `0`。
- `stop`：结束位置，不包含该位置。
- `step`：步长，默认 `1`；为负数表示反向切片。

```python
aList = [3, 4, 5, 6, 7, 9, 11, 13, 15, 17]

aList[:]                   # 原列表的浅复制
aList[::-1]                # 逆序
aList[::2]                 # 偶数位置元素
aList[1::2]                # 奇数位置元素
aList[3:6]                 # 下标 [3, 6) 的元素
aList[0:100]               # 越界时自动截断
aList[100:]                # []
aList[-15:3]               # 起始位置越界时截断
aList[3:-10:-1]            # 反向切片
```

注意：

- 普通下标越界会报错。
- 切片越界不会报错。
- 列表切片可用于插入、替换、删除元素。
- 字符串也支持切片，但字符串不可修改。

```python
aList = [3, 5, 7]
aList[len(aList):] = [9]   # 尾部追加
aList[:0] = [1, 2]         # 头部插入
aList[3:3] = [4]           # 中间插入
# [1, 2, 3, 4, 5, 7, 9]
```

## 7. 列表推导式

基本格式：

```python
[表达式 for 变量 in 可迭代对象 if 条件]
```

### 筛选元素

```python
aList = [-1, -4, 6, 7.5, -2.3, 9, -11]
[i for i in aList if i > 0]
# [6, 7.5, 9]
```

### 嵌套列表平铺

```python
vec = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
[num for elem in vec for num in elem]
# [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

等价于：

```python
result = []
for elem in vec:
    for num in elem:
        result.append(num)
```

更高效的一层平铺方法：

```python
from itertools import chain
list(chain(*vec))
```

### 多重循环

```python
[(x, y) for x in [1, 2, 3] for y in [3, 1, 4] if x != y]
# [(1, 3), (1, 4), (2, 3), (2, 1), (2, 4), (3, 1), (3, 4)]
```

### 矩阵转置

```python
matrix = [[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]]
[[row[i] for row in matrix] for i in range(4)]
# [[1, 5, 9], [2, 6, 10], [3, 7, 11], [4, 8, 12]]
```

也可以用：

```python
list(map(list, zip(*matrix)))
```

### 推导式中使用函数和条件表达式

```python
def f(v):
    if v % 2 == 0:
        v = v ** 2
    else:
        v = v + 1
    return v

[f(v) for v in [2, 3, 4, -1] if v > 0]
# [4, 4, 16]

[v ** 2 if v % 2 == 0 else v + 1 for v in [2, 3, 4, -1] if v > 0]
# [4, 4, 16]
```

## 8. 集合

集合特点：

- 无序。
- 元素不重复。
- 元素必须可哈希。

### 集合常用方法

| 方法 | 功能 |
|---|---|
| `add(x)` | 添加一个元素，重复元素自动忽略 |
| `update(iterable)` | 批量添加元素，重复元素自动忽略 |
| `remove(x)` | 删除元素，元素不存在抛 `KeyError` |
| `discard(x)` | 删除元素，元素不存在不报错 |
| `pop()` | 随机删除并返回一个元素，空集合抛 `KeyError` |
| `clear()` | 清空集合 |

```python
s = {1, 2}
s.add(3)
s.update({3, 4})
s.discard(5)               # 不报错
s.remove(5)                # KeyError
s.pop()                    # 删除并返回一个元素
```

### 集合运算

| 运算 | 符号 | 方法 |
|---|---|---|
| 并集 | `A | B` | `A.union(B)` |
| 交集 | `A & B` | `A.intersection(B)` |
| 差集 | `A - B` | `A.difference(B)` |
| 对称差集 | `A ^ B` | `A.symmetric_difference(B)` |
| 真子集 | `A < B` | - |

```python
a_set = {8, 9, 10, 11, 12, 13}
b_set = {0, 1, 2, 3, 7, 8}

a_set | b_set              # 并集
a_set & b_set              # 交集
a_set - b_set              # 差集
a_set ^ b_set              # 对称差集
```

### `intersection()` 与 `intersection_update()`

`intersection(...)`：返回新的交集集合，不改变原集合。

```python
A = {1, 2, 3}
B = {2, 3, 4}
C = A.intersection(B)
# C == {2, 3}
# A 仍然是 {1, 2, 3}
```

`intersection_update(...)`：把当前集合更新为交集结果，无返回值。

```python
A = {1, 2, 3}
B = {2, 3, 4}
A.intersection_update(B)
# A == {2, 3}
```

记忆：

- 要保留原集合：用 `intersection()`。
- 要直接修改原集合、节省内存：用 `intersection_update()`。

## 9. 字典

### 创建字典

```python
x = dict()                 # 空字典
x = {}                     # 空字典

keys = ["a", "b", "c", "d"]
values = [1, 2, 3, 4]
dictionary = dict(zip(keys, values))

d = dict(name="Dong", age=39)

dict.fromkeys(["name", "age", "sex"])
dict.fromkeys([3, 5, 7], 666)
```

注意：`dict.fromkeys(keys, [])` 会让所有键共享同一个列表。

```python
d = dict.fromkeys([3, 5, 7], [])
d[3].append(666)
# {3: [666], 5: [666], 7: [666]}
```

### 字典推导式

```python
{num: chr(num) for num in range(97, 103)}
# {97: 'a', 98: 'b', 99: 'c', 100: 'd', 101: 'e', 102: 'f'}
```

### 字典元素访问

```python
aDict = {"age": 39, "score": [98, 97], "name": "Dong", "sex": "male"}

aDict["age"]               # 39
aDict["address"]           # KeyError
aDict.get("age")           # 39
aDict.get("address", "Not Exists.")  # 'Not Exists.'
```

推荐用 `get()` 避免键不存在导致程序崩溃。

### 添加、修改、删除

```python
aDict = {"age": 35, "name": "Dong", "sex": "male"}
aDict["age"] = 39          # 修改
aDict["address"] = "SDIBT" # 添加

aDict.update({"a": 97, "age": 39})

del aDict["age"]           # 删除指定键
aDict.pop("age")           # 删除并返回指定键对应的值
aDict.popitem()            # 弹出并删除一个键值对
aDict.clear()              # 清空字典
```

### 字典遍历

```python
for key in aDict:
    print(key)             # 默认遍历键

for key, value in aDict.items():
    print(key, value)      # 遍历键值对

for value in aDict.values():
    print(value)           # 遍历值
```

## 10. 函数参数

### 默认参数

默认参数在函数定义时确定，只初始化一次。

```python
i = 3

def f(n=i):
    print(n)

f()                        # 3
i = 5
f()                        # 3
```

重新定义函数后，默认参数才会重新取值。

### 关键参数

关键参数可以按名字传参，实参顺序可以和形参顺序不一致。

```python
def demo(a, b, c=5):
    print(a, b, c)

demo(3, 7)                 # 3 7 5
demo(c=8, a=9, b=0)         # 9 0 8
```

### 可变长度参数

`*args` 接收任意多个位置实参，放入元组。

```python
def demo(*p):
    print(p)

demo(1, 2, 3)              # (1, 2, 3)
demo(1, 2, 3, 4, 5, 6, 7)  # (1, 2, 3, 4, 5, 6, 7)
```

`**kwargs` 接收任意多个关键实参，放入字典。

## 11. `lambda` 表达式

`lambda` 表达式用于定义匿名函数，只能包含一个表达式，表达式结果就是返回值。

常见场景：

- `sorted()` 的 `key` 参数。
- `list.sort()` 的 `key` 参数。
- `max()`、`min()` 的 `key` 参数。
- `map()`、`filter()` 的函数参数。

```python
f = lambda x, y, z: x + y + z
f(1, 2, 3)                 # 6

g = lambda x, y=2, z=3: x + y + z
g(1)                       # 6
g(2, z=4, y=5)              # 11
```

lambda 可以放在列表或字典中：

```python
L = [lambda x: x ** 2, lambda x: x ** 3, lambda x: x ** 4]
L[0](2), L[1](2), L[2](2)  # 4, 8, 16

D = {
    "f1": lambda: 2 + 3,
    "f2": lambda: 2 * 3,
    "f3": lambda: 2 ** 3,
}
D["f1"](), D["f2"](), D["f3"]()  # 5, 6, 8
```

作为函数参数：

```python
L = [1, 2, 3, 4, 5]
list(map(lambda x: x + 10, L))
# [11, 12, 13, 14, 15]

data.sort(key=lambda num: len(str(num)))
```

## 12. 控制结构

### `for` / `while` 的 `else`

循环正常结束时会执行 `else`；如果被 `break` 打断，则不执行 `else`。

```python
s = 0
for i in range(1, 101):
    s += i
else:
    print(s)
```

求 `1 + 2 + ... + 100` 可直接用：

```python
sum(range(1, 101))          # 5050
```

### `break` 和 `continue`

`break`：结束当前最近一层循环。

`continue`：跳过本次循环中后续语句，直接进入下一次循环。

```python
for n in range(100, 1, -1):
    if n % 2 == 0:
        continue
```

## 13. 字符串

### 字符串格式化：`format()`

```python
"{:.3f}".format(1 / 3)             # '0.333'
"{:%}".format(3.5)                 # '350.000000%'
"{:_}".format(10000000)            # '10_000_000'
"{:,}".format(10000000)            # '10,000,000'
```

进制格式化：

```python
"The number {0} in hex is: {0:#x}, in oct is {0:#o}".format(55)
# The number 55 in hex is: 0x37, in oct is 0o67
```

关键参数：

```python
"my name is {name}, my age is {age}".format(name="Dong", age=38)
```

下标访问：

```python
position = (5, 8, 13)
"X: {0[0]}; Y: {0[1]}; Z: {0[2]}".format(position)
```

### f-string

Python 3.6 开始支持 f-string，形式更简洁。

```python
name = "Dong"
age = 39
f"My name is {name}, and I am {age} years old."
```

可以指定宽度和精度：

```python
width = 10
precision = 4
value = 11 / 3
f"result: {value:{width}.{precision}}"
```

Python 3.8+ 支持调试写法：

```python
h, w = 3, 4
f"{h*w=}"                  # 'h*w=12'
```

### 字符串切片

字符串支持切片，但只能读取，不能修改。

```python
"Explicit is better than implicit."[0:8]
# 'Explicit'

"Explicit is better than implicit."[9:23]
# 'is better than'
```

## 14. `eval()` 安全问题

`eval()` 会执行字符串中的 Python 表达式，如果直接对用户输入使用，可能带来严重安全风险。

危险示例：

```python
eval("__import__('os').system('md testtest')")
```

更安全的做法是使用 `ast.literal_eval()`，它只能解析合法的字面量，不能执行任意代码。

```python
import ast

ast.literal_eval("[1, 2, 3]")
```

## 15. 易错题速记

- `int("11111", 2) == 31`
- `chr(ord("D") + 2) == "F"`
- `3 ** 2 + 5 == 14`
- `3 == 3 is not True` 的值是 `True`，因为链式比较等价于 `(3 == 3) and (3 is not True)`。
- `(3 == 3) is not True` 的值是 `False`。
- `3 in [1, 2, 3, 4]` 是 `True`。
- `3 not in [1, 2, 3, 4]` 是 `False`。
- `is` 判断对象引用是否相同。
- `del` 可以删除列表元素，也可以删除整个列表。
- `x = 3; x += 6` 后，`x == 9`。
- `13 // 4 == 3`
- `-13 // 4 == -4`
- `-10 % 4 == 2`
- `10 % -3 == -2`
- `bool(range(8, 5)) == False`
- `sum(map(int, str(123456))) == 21`
- `eval("3*2" + "22") == 622`
- `max(["121", "34"]) == "34"`，字符串按字典序比较。
- `[1, 2, 3] * 2 == [1, 2, 3, 1, 2, 3]`
