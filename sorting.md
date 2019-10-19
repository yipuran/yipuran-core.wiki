# 複数ソート
## DyComparator&lt;T&gt;
ソート対象オブジェクトの Comparableフィールド名称を並べて指定することで、
ソートの順序を指定する。<br>

以下３通りの昇順、降順を指定できる。<br>

 - 全て昇順指定
 - 要素毎に昇順、降順の指定
 - 全て降順指定

**（使用例）**

全て昇順指定
```Java
List<Foo> list = list.stream()
.sorted(DyComparator.of().build("width", "height", "depth"))
.collect(Collectors.toList());
```

要素毎に昇順、降順の指定  ( true=降順、false=昇順 )
```Java
List<Foo> list = list.stream()
.sorted(DyComparator.of().build(new String[]{ "width", "height","depth" }
                               , new boolean[]{ true, false, true }))
.collect(Collectors.toList());
```
全て降順指定
```Java
List<Foo> list = list.stream()
.sorted(DyComparator.of().reversed("width", "height", "depth"))
.collect(Collectors.toList());
```
