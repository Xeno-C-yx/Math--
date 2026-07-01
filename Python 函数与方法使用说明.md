# Python 函数与方法使用说明

> 根据照片中的 Python 重点整理，偏向“怎么用、返回什么、会不会修改原对象、易错点”。

## 0. 先分清：函数、方法、原地操作

### 函数

函数通常直接调用：

```python
len([1, 2, 3])
sorted([3, 1, 2])
sum([1, 2, 3])
```

### 方法

方法属于某个对象，通过 `对象.方法()` 调用：

```python
a = [3, 1, 2]
a.sort()
a.reverse()
```

### 最容易考的区别

| 写法                             | 是否修改原对象    | 返回值         |
| ------------------------------ | ---------- | ----------- |
| `list.sort()`                  | 修改原列表      | `None`      |
| `list.reverse()`               | 修改原列表      | `None`      |
| `sorted(iterable)`             | 不修改原对象     | 新列表         |
| **`reversed(seq)`**            | **不修改原对象** | **反向迭代器**   |
| `list.append(x)`               | 修改原列表      | `None`      |
| `list.extend(iterable)`        | 修改原列表      | `None`      |
| `list.insert(i, x)`            | 修改原列表      | `None`      |
| `list.remove(x)`               | 修改原列表      | `None`      |
| **`list.pop([i])`**            | **修改原列表**  | **被删除元素**   |
| `list.copy()`                  | 不修改原列表     | **新列表，浅复制** |
| `set.add(x)`                   | 修改原集合      | `None`      |
| `set.update(...)`              | 修改原集合      | `None`      |
| `set.intersection(...)`        | 不修改原集合     | **新集合**     |
| `set.intersection_update(...)` | 修改原集合      | `None`      |
| `dict.update(...)`             | 修改原字典      | `None`      |
| `dict.get(key, default)`       | 不修改原字典     | **对应值或默认值**     |
| `dict.pop(key)`                | 修改原字典      | **被删除键对应的值**    |

## 1. 列表方法

### `append(x)`

作用：在列表尾部追加一个元素。

是否原地修改：是。

返回值：`None`。

```python
a = [1, 2, 3]
a.append(4)
print(a)        # [1, 2, 3, 4]
```

注意：`append()` 是把参数整体作为一个元素追加。

```python
a = [1, 2]
a.append([3, 4])
print(a)        # [1, 2, [3, 4]]
```

### `extend(iterable)`

作用：把一个可迭代对象中的元素逐个追加到列表尾部。

是否原地修改：是。

返回值：`None`。

```python
a = [1, 2]
a.extend([3, 4])
print(a)        # [1, 2, 3, 4]
```

对比：

```python
a.append([3, 4])   # [1, 2, [3, 4]]
a.extend([3, 4])   # [1, 2, 3, 4]
```

### `insert(index, x)`

作用：在指定下标位置插入元素。

是否原地修改：是。

返回值：`None`。

```python
a = [1, 2, 3]
a.insert(0, 0)
print(a)        # [0, 1, 2, 3]
```

注意：在列表头部或中间频繁插入效率较低，因为后面的元素需要移动。

### `pop(index=-1)`

作用：删除并返回指定位置的元素，默认删除最后一个。

是否原地修改：是。

返回值：被删除的元素。

```python
a = [1, 2, 3]
x = a.pop()
print(x)        # 3
print(a)        # [1, 2]
```

易错点：

```python
[].pop()        # IndexError
[1, 2].pop(5)   # IndexError
```

### `remove(value)`

作用：删除列表中第一个值等于 `value` 的元素。

是否原地修改：是。

返回值：`None`。

```python
a = [1, 2, 2, 3]
a.remove(2)
print(a)        # [1, 2, 3]
```

易错点：如果元素不存在，会报错。

```python
[1, 2, 3].remove(9)    # ValueError
```

### `clear()`

作用：清空列表。

是否原地修改：是。

返回值：`None`。

```python
a = [1, 2, 3]
a.clear()
print(a)        # []
```

### `sort(key=None, reverse=False)`

作用：对列表进行原地排序。

是否原地修改：是。

返回值：`None`。

```python
a = [3, 1, 2]
a.sort()
print(a)        # [1, 2, 3]
```

按字符串形式排序：

```python
a = [0, 1, 10, 2, 3]
a.sort(key=str)
print(a)        # [0, 1, 10, 2, 3]
```

按转换成字符串后的长度降序：

```python
a = [6, 0, 1, 7, 4, 3, 2, 8, 5, 10, 9]
a.sort(key=lambda item: len(str(item)), reverse=True)
print(a)        # [10, 6, 0, 1, 7, 4, 3, 2, 8, 5, 9]
```

重点：

- `sort()` 会改变原列表。
- `sort()` 没有返回值，不要写 `b = a.sort()`。
- 如果要保留原列表，用 `sorted(a)`。

### `reverse()`

作用：把列表原地逆序。

是否原地修改：是。

返回值：`None`。

```python
a = [1, 2, 3]
a.reverse()
print(a)        # [3, 2, 1]
```

重点：

- `reverse()` 只是把当前顺序反过来，不是降序排序。
- 如果要降序排序，用 `sort(reverse=True)` 或 `sorted(a, reverse=True)`。

### `copy()`

作用：返回列表的浅复制。

是否原地修改：否。

返回值：新列表。

```python
a = [1, 2, 3]
b = a.copy()
```

浅复制易错点：如果列表中有子列表，子列表仍然共享引用。

```python
a = [1, 2, [3, 4]]
b = a.copy()
b[2].append(5)
print(a)        # [1, 2, [3, 4, 5]]
```

## 2. 列表切片

格式：

```python
列表[start:stop:step]
```

特点：

- 包含 `start`。
- 不包含 `stop`。
- `step` 默认为 `1`。
- `step` 为负数时表示反向切片。
- 切片越界不会报错，普通下标越界会报错。

```python
a = [3, 4, 5, 6, 7, 9, 11, 13, 15, 17]

a[:]             # 返回整个列表的浅复制
a[::-1]          # 逆序
a[::2]           # [3, 5, 7, 11, 15]
a[1::2]          # [4, 6, 9, 13, 17]
a[3:6]           # [6, 7, 9]
a[0:100]         # 越界截断
a[100:]          # []
a[100]           # IndexError
```

切片还可以用于修改列表。

```python
a = [3, 5, 7]
a[len(a):] = [9]     # 尾部追加
a[:0] = [1, 2]       # 头部插入
a[3:3] = [4]         # 中间插入
print(a)             # [1, 2, 3, 4, 5, 7, 9]
```

## 3. 排序相关函数

### `sorted(iterable, key=None, reverse=False)`

作用：对可迭代对象排序，返回新列表。

是否修改原对象：否。

返回值：新列表。

```python
x = [3, 1, 2]
y = sorted(x)
print(y)        # [1, 2, 3]
print(x)        # [3, 1, 2]
```

`key` 指定排序规则：

```python
x = ["aaaa", "bc", "d", "b", "ba"]
sorted(x, key=len)
# ['d', 'b', 'bc', 'ba', 'aaaa']
```

如果长度相同，再按字符串本身排序：

```python
sorted(x, key=lambda item: (len(item), item))
# ['b', 'd', 'ba', 'bc', 'aaaa']
```

对嵌套列表排序：

```python
from operator import itemgetter

gameresult = [
    ["Bob", 95.0, "A"],
    ["Alan", 86.0, "C"],
    ["Mandy", 83.5, "A"],
    ["Rob", 89.3, "E"],
]

sorted(gameresult, key=itemgetter(2))      # 按第 3 个元素排序
sorted(gameresult, key=itemgetter(2, 0))   # 先按第 3 个，再按第 1 个
```

### `reversed(seq)`

作用：返回一个反向迭代器。

是否修改原对象：否。

返回值：`reversed` 对象。

```python
x = [1, 2, 3]
r = reversed(x)
print(r)            # <list_reverseiterator object ...>
list(r)             # [3, 2, 1]
```

注意：`reversed(x)` 不等于 `x.reverse()`。

## 4. 集合方法和运算

集合特点：

- 无序。
- 不重复。
- 元素必须可哈希。

### `add(x)`

作用：向集合中添加一个元素。

是否原地修改：是。

返回值：`None`。

```python
s = {1, 2}
s.add(3)
print(s)        # {1, 2, 3}
```

如果元素已存在，会自动忽略。

### `update(iterable)`

作用：把另一个集合或可迭代对象中的元素批量加入当前集合。

是否原地修改：是。

返回值：`None`。

```python
s = {1, 2}
s.update({2, 3, 4})
print(s)        # {1, 2, 3, 4}
```

### `remove(x)`

作用：删除指定元素。

是否原地修改：是。

返回值：`None`。

易错点：元素不存在会报 `KeyError`。

```python
s = {1, 2, 3}
s.remove(2)
s.remove(9)     # KeyError
```

### `discard(x)`

作用：删除指定元素。

是否原地修改：是。

返回值：`None`。

特点：元素不存在也不报错。

```python
s = {1, 2, 3}
s.discard(9)    # 不报错
```

### `pop()`

作用：随机删除并返回集合中的一个元素。

是否原地修改：是。

返回值：被删除元素。

```python
s = {1, 2, 3}
x = s.pop()
```

易错点：空集合调用 `pop()` 会报 `KeyError`。

### `clear()`

作用：清空集合。

是否原地修改：是。

返回值：`None`。

```python
s = {1, 2, 3}
s.clear()
print(s)        # set()
```

### `union(...)` / `|`

作用：并集。

是否修改原集合：否。

返回值：新集合。

```python
A = {1, 2, 3}
B = {3, 4, 5}
A | B
A.union(B)
# {1, 2, 3, 4, 5}
```

### `intersection(...)` / `&`

作用：交集。

是否修改原集合：否。

返回值：新集合。

```python
A = {1, 2, 3}
B = {2, 3, 4}
C = A.intersection(B)
print(C)        # {2, 3}
print(A)        # {1, 2, 3}
```

### `intersection_update(...)` / `&=`

作用：把当前集合更新为交集。

是否原地修改：是。

返回值：`None`。

```python
A = {1, 2, 3}
B = {2, 3, 4}
A.intersection_update(B)
print(A)        # {2, 3}
```

核心区别：

```python
A.intersection(B)          # 返回新集合，不改 A
A.intersection_update(B)   # 直接修改 A，无返回值
```

### `difference(...)` / `-`

作用：差集，返回当前集合中有、其他集合中没有的元素。

是否修改原集合：否。

返回值：新集合。

```python
A = {1, 2, 3}
B = {2, 4}
A - B                      # {1, 3}
A.difference(B)             # {1, 3}
```

注意：`A - B` 和 `B - A` 通常不一样。

### `difference_update(...)` / `-=`

作用：把当前集合更新为差集。

是否原地修改：是。

返回值：`None`。

```python
A = {1, 2, 3}
B = {2, 4}
A.difference_update(B)
print(A)        # {1, 3}
```

### `^` 对称差集

作用：返回两个集合中不同时存在的元素。

```python
A = {1, 2, 3}
B = {3, 4, 5}
A ^ B           # {1, 2, 4, 5}
```

### 集合包含关系

```python
x = {1, 2, 3}
y = {1, 2, 5}
z = {1, 2, 3, 4}

x < y           # False
x < z           # True，x 是 z 的真子集
```

## 5. 字典方法

### 创建字典

```python
dict()
{}

keys = ["a", "b", "c", "d"]
values = [1, 2, 3, 4]
dict(zip(keys, values))

dict(name="Dong", age=39)
```

### `dict.fromkeys(keys, value=None)`

作用：用一组键创建字典，所有键默认对应同一个值。

```python
dict.fromkeys(["name", "age", "sex"])
# {'name': None, 'age': None, 'sex': None}

dict.fromkeys([3, 5, 7], 666)
# {3: 666, 5: 666, 7: 666}
```

易错点：如果默认值是列表等可变对象，所有键会共享同一个对象。

```python
d = dict.fromkeys([3, 5, 7], [])
d[3].append(666)
print(d)        # {3: [666], 5: [666], 7: [666]}
```

### `get(key, default=None)`

作用：返回指定键对应的值；键不存在时返回默认值。

是否修改原字典：否。

```python
d = {"age": 39, "name": "Dong"}
d.get("age")                    # 39
d.get("address")                # None
d.get("address", "Not Exists.") # 'Not Exists.'
```

对比：

```python
d["address"]    # KeyError
d.get("address", "Not Exists.")  # 不报错
```

### `update(other)`

作用：用另一个字典或键值对更新当前字典。

是否原地修改：是。

返回值：`None`。

```python
d = {"age": 37, "name": "Dong"}
d.update({"age": 39, "a": 97})
print(d)        # {'age': 39, 'name': 'Dong', 'a': 97}
```

规则：

- 如果键存在，修改原来的值。
- 如果键不存在，添加新键值对。

### `pop(key[, default])`

作用：删除指定键，并返回对应的值。

是否原地修改：是。

返回值：被删除键对应的值。

```python
d = {"age": 37, "name": "Dong"}
x = d.pop("age")
print(x)        # 37
print(d)        # {'name': 'Dong'}
```

如果键不存在且没有默认值，会报 `KeyError`。

```python
d.pop("address", "Not Exists.")
```

### `popitem()`

作用：弹出并删除一个键值对。

是否原地修改：是。

返回值：`(key, value)` 元组。

```python
d = {"age": 37, "name": "Dong", "sex": "male"}
d.popitem()
```

空字典调用会报错。

### `clear()`

作用：清空字典。

是否原地修改：是。

返回值：`None`。

```python
d.clear()
```

### `copy()`

作用：返回字典的浅复制。

是否原地修改：否。

返回值：新字典。

```python
d2 = d.copy()
```

### `keys()`、`values()`、`items()`

```python
d = {"age": 39, "score": [98, 97], "name": "Dong", "sex": "male"}

d.keys()        # 所有键
d.values()      # 所有值
d.items()       # 所有键值对
```

遍历字典时，默认遍历键：

```python
for key in d:
    print(key)

for key, value in d.items():
    print(key, value)

for value in d.values():
    print(value)
```

### `del`

`del` 不是方法，是语句，可删除字典元素。

```python
del d["age"]
```

也可以删除列表中的元素或整个变量。

## 6. 常用内置函数

### `len(x)`

作用：返回元素个数。

```python
len([1, 2, 3])      # 3
len("abc")          # 3
len({"a": 1})       # 1
```

注意：`zip()` 返回的是迭代器，不能直接 `len(zip(...))`。

```python
len(list(zip([1, 2, 3], "abcdefg")))   # 3
```

### `max()` / `min()`

作用：返回最大值/最小值。

```python
max([1, 2, 3])                      # 3
min([1, 2, 3])                      # 1
max(["121", "34"])                  # '34'，字符串按字典序比较
```

带 `key` 参数：

```python
max([1, 20, 300], key=lambda x: len(str(x)))  # 300
```

### `sum(iterable)`

作用：对可迭代对象求和。

```python
sum([1, 2, 3])                       # 6
sum(range(1, 101))                   # 5050
sum(map(int, str(123456)))           # 21
```

### `all(iterable)`

作用：所有元素都为真时返回 `True`。

```python
all([1, 2, 3])       # True
all([1, 0, 3])       # False
all([])              # True
```

### `any(iterable)`

作用：只要有一个元素为真就返回 `True`。

```python
any([0, "", 3])      # True
any([0, "", []])     # False
any([])              # False
```

### `abs(x)`

作用：返回绝对值；复数返回模。

```python
abs(-3)              # 3
abs(3 + 4j)          # 5.0
```

### `bool(x)`

作用：判断对象的布尔值。

常见假值：

```python
False
0
0.0
""
[]
()
{}
set()
range(8, 5)
None
```

```python
bool(range(8, 5))    # False
```

### `bin()`、`oct()`、`hex()`

作用：把整数转成二进制、八进制、十六进制字符串。

```python
bin(555)             # '0b1000101011'
oct(555)             # '0o1053'
hex(555)             # '0x22b'
```

### `int(x, base=10)`

作用：把数字或字符串转成整数。

```python
int(-3.2)            # -3
int("111", 2)        # 7
int("0b111", 0)      # 7
int("22b", 16)       # 555
int("111", 6)        # 43
```

注意：

- `int(浮点数)` 是截断小数部分，不是四舍五入。
- 非十进制字符串要指定 `base`，或用 `base=0` 自动识别前缀。

### `float(x)`

作用：把对象转成浮点数。

```python
float(3)             # 3.0
float("3.5")         # 3.5
float("inf")         # inf
```

### `complex()`

作用：生成复数。

```python
complex(3, 4)        # (3+4j)
```

### `ascii(obj)`

作用：返回对象的 ASCII 码表示形式，对非 ASCII 字符进行转义。

```python
ascii("微信公众号：Python小屋")
```

### `bytes()` 与 `bytearray()`

`bytes()`：创建不可变字节串。

`bytearray()`：创建可变字节数组。

```python
bytes(5)
bytes((97, 98, 99))              # b'abc'
bytes("董付国", "utf8")

bytearray(5)
bytearray((65, 97, 103))         # bytearray(b'Aag')
bytearray("社会主义核心价值观", "gbk")
```

### `callable(obj)`

作用：判断对象是否可调用。

```python
callable(print)       # True
callable(3)           # False
```

函数、类、lambda 表达式、实现了 `__call__()` 的对象通常是可调用对象。

## 7. 迭代相关函数

### `zip()`

作用：把多个可迭代对象中对应位置的元素打包。

返回值：`zip` 迭代器。

```python
list(zip(["a", "b", "c"], [1, 2]))
# [('a', 1), ('b', 2)]
```

如果长度不同，以最短的为准。

矩阵转置：

```python
matrix = [[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]]
list(map(list, zip(*matrix)))
# [[1, 5, 9], [2, 6, 10], [3, 7, 11], [4, 8, 12]]
```

### `enumerate(iterable, start=0)`

作用：给可迭代对象添加编号，返回 `(索引, 元素)`。

```python
list(enumerate("abcd"))
# [(0, 'a'), (1, 'b'), (2, 'c'), (3, 'd')]

for index, value in enumerate(range(10, 15)):
    print(index, value)
```

指定起始编号：

```python
for item in enumerate(range(5), 6):
    print(item, end=",")
# (6, 0),(7, 1),(8, 2),(9, 3),(10, 4),
```

### `map(function, iterable)`

作用：把函数应用到可迭代对象的每个元素上。

返回值：`map` 迭代器。

```python
list(map(lambda x: x + 10, [1, 2, 3]))
# [11, 12, 13]
```

### `filter(function, iterable)`

作用：筛选元素，只保留让函数结果为真的元素。

返回值：`filter` 迭代器。

```python
list(filter(lambda x: x > 0, [-1, 0, 2, 3]))
# [2, 3]
```

### `reduce(function, iterable)`

作用：把可迭代对象中的元素按规则累积计算。

Python 3 中需要导入：

```python
from functools import reduce

reduce(lambda x, y: x + y, [1, 2, 3, 4])
# 10
```

## 8. 函数参数

### 默认参数

默认参数在函数定义时确定，只初始化一次。

```python
i = 3

def f(n=i):
    print(n)

f()             # 3
i = 5
f()             # 3
```

如果重新定义函数，默认参数会重新取当前值。

### 关键参数

按参数名传值，实参顺序可以和形参顺序不同。

```python
def demo(a, b, c=5):
    print(a, b, c)

demo(3, 7)                 # 3 7 5
demo(c=8, a=9, b=0)         # 9 0 8
```

### `*args`

接收任意多个位置参数，保存为元组。

```python
def demo(*p):
    print(p)

demo(1, 2, 3)              # (1, 2, 3)
```

### `**kwargs`

接收任意多个关键参数，保存为字典。

```python
def demo(**kw):
    print(kw)

demo(name="Dong", age=39)
# {'name': 'Dong', 'age': 39}
```

## 9. `lambda` 表达式

作用：创建匿名函数。

特点：

- 只能写一个表达式。
- 表达式结果就是返回值。
- 常用于 `key=`、`map()`、`filter()` 等位置。

```python
f = lambda x, y, z: x + y + z
f(1, 2, 3)                  # 6

g = lambda x, y=2, z=3: x + y + z
g(1)                        # 6
g(2, z=4, y=5)               # 11
```

列表中保存 lambda：

```python
L = [lambda x: x ** 2, lambda x: x ** 3, lambda x: x ** 4]
L[0](2), L[1](2), L[2](2)
# 4, 8, 16
```

字典中保存 lambda：

```python
D = {
    "f1": lambda: 2 + 3,
    "f2": lambda: 2 * 3,
    "f3": lambda: 2 ** 3,
}

D["f1"](), D["f2"](), D["f3"]()
# 5, 6, 8
```

排序中使用 lambda：

```python
data = [3, 8, 14, 12, 10, 16, 9, 0, 2, 13, 4, 15, 11, 7, 19, 5, 1, 17, 6, 18]
data.sort(key=lambda num: len(str(num)))
```

## 10. 字符串格式化

### `str.format()`

作用：格式化字符串。

```python
"{:.3f}".format(1 / 3)             # '0.333'
"{:%}".format(3.5)                 # '350.000000%'
"{:_}".format(10000000)            # '10_000_000'
"{:,}".format(10000000)            # '10,000,000'
```

进制格式：

```python
"{0:#x}".format(55)       # '0x37'
"{0:#o}".format(55)       # '0o67'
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

配合 `map()`：

```python
weather = [
    ("Monday", "rainy"),
    ("Tuesday", "sunny"),
    ("Wednesday", "sunny"),
]

formatter = "Weather of '{0[0]}' is '{0[1]}'".format
for item in map(formatter, weather):
    print(item)
```

### f-string

Python 3.6+ 支持。

```python
name = "Dong"
age = 39
f"My name is {name}, and I am {age} years old."
```

可以写表达式：

```python
h, w = 3, 4
f"{h*w}"         # '12'
```

Python 3.8+ 支持调试写法：

```python
f"{h*w=}"        # 'h*w=12'
```

## 11. 字符串切片

字符串可以切片，但字符串不可修改。

```python
s = "Explicit is better than implicit."
s[:8]            # 'Explicit'
s[9:23]          # 'is better than'
```

和列表一样：

- 包含起始位置。
- 不包含结束位置。
- 越界不会报错。
- 步长可为负数。

## 12. `eval()` 和 `ast.literal_eval()`

### `eval()`

作用：把字符串当作 Python 表达式执行。

```python
eval("3*2" + "22")         # 622，因为表达式变成 "3*222"
```

危险点：如果对用户输入使用 `eval()`，可能执行恶意代码。

```python
eval("__import__('os').system('md testtest')")
```

### `ast.literal_eval()`

作用：安全地解析字面量，不能执行任意代码。

```python
import ast

ast.literal_eval("[1, 2, 3]")
ast.literal_eval("{'a': 1}")
```

推荐：需要解析列表、字典、元组、数字、字符串等字面量时，用 `ast.literal_eval()`，不要直接用 `eval()`。

## 13. 常见表达式速记

```python
int("11111", 2)                    # 31
chr(ord("D") + 2)                  # 'F'
3 ** 2 + 5                         # 14
3 == 3 is not True                 # True
(3 == 3) is not True               # False
3 in [1, 2, 3, 4]                  # True
3 not in [1, 2, 3, 4]              # False
13 // 4                            # 3
-13 // 4                           # -4
-10 % 4                            # 2
10 % -3                            # -2
bool(range(8, 5))                  # False
sum(map(int, str(123456)))         # 21
max(["121", "34"])                 # '34'
[1, 2, 3] * 2                      # [1, 2, 3, 1, 2, 3]
```

## 14. 一句话记忆表

| 名称 | 一句话记忆 |
|---|---|
| `append()` | 列表尾部加一个整体 |
| `extend()` | 列表尾部展开追加多个 |
| `insert()` | 指定位置插入 |
| `pop()` | 删除并返回 |
| `remove()` | 按值删除第一个 |
| `clear()` | 清空 |
| `sort()` | 列表原地排序，无返回值 |
| `reverse()` | 列表原地逆序，无返回值 |
| `sorted()` | 返回排序后的新列表 |
| `reversed()` | 返回反向迭代器 |
| `copy()` | 浅复制 |
| `intersection()` | 交集，新集合 |
| `intersection_update()` | 交集，改原集合 |
| `get()` | 字典安全取值 |
| `update()` | 字典/集合批量更新 |
| `keys()` | 字典所有键 |
| `values()` | 字典所有值 |
| `items()` | 字典所有键值对 |
| `enumerate()` | 自动编号 |
| `zip()` | 对应位置打包 |
| `map()` | 逐个映射 |
| `filter()` | 逐个筛选 |
| `lambda` | 临时匿名小函数 |
| `format()` | 字符串格式化 |
| `eval()` | 执行字符串表达式，危险 |
| `literal_eval()` | 安全解析字面量 |
