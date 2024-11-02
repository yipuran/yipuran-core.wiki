## 順列・組み合わせ

### 順列（org.yipuran.util.pch.Permutation）

```java
List<List<String>> list = Permutation.of(Arrays.asList("A", "B", "C")).compute(3);
```
要素の数 ＜ 長さ　は、IllegalArgumentException を発生する。
これを回避するには、以下 RepeatablePermutation）を使用する

### 繰り返しを許す順列（org.yipuran.util.pch.RepeatablePermutation）
```java
List<List<String>> list = RepeatablePermutation.of(Arrays.asList("A", "B", "C")).compute(4);
```

### 組み合わせ（org.yipuran.util.pch.Combinations）
```java
List<List<String>> list = Combinations.of(Arrays.asList("A", "B", "C")).compute(3);
```
要素の数 ＜ 長さ　は、IllegalArgumentException を発生する。

これを回避するには、以下の Homogeneous を使用してから、
RepeatablePermutation で繰り返しのある順列を作成して distinct をする。
ただし、distinct を実行するので要素は、equals と hashCode を適切に持っていなければならない。
```java
Homogeneous.of(Arrays.asList("A", "B", "C")).compute(4).stream()
.map(e->RepeatablePermutation.of(e).compute(4))
.collect(ArrayList<List<String>>::new, (r, t)->r.addAll(t), (r, t)->{})
.stream().distinct()
.map(e->e.stream().collect(Collectors.joining(""))).forEach(System.out::println);
```

### 重複あり組み合わせ（org.yipuran.util.pch.Homogeneous）

```java
List<List<String>> list = Homogeneous.of(Arrays.asList("A", "B", "C")).compute(3);
```

## デカルト積（org.yipuran.util.pch.Cartesian）
同じ型の複数の **List** から、デカルト積を求める。
```java
List<String> list1 = Arrays.asList("A", "B", "C");
List<String> list2 = Arrays.asList("1", "2");

Cartesian<String> cartesian = Cartesian.of(list1, list2);

List<List<String>> result = cartesian.product();
```
結果、
```json
[[A, 1], [A, 2], [B, 1], [B, 2], [C, 1], [C, 2]]
```
