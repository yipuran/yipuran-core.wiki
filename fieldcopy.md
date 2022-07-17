## フィールドのコピー

**同じ型クラス間が前提の**、属性フィールド値のコピー

### FieldCopy&lt;T&gt;　単一のフィールド名指定

```Java
public static <T> Consumer<T> of(FieldCopy<T> function, T t)
```
function が、コピーするフィールド名返して、t オブジェクトからコピーを行う Consumerを返す。

サンプル
```Java
public class Item{
   int value;
}
```
```Java
FieldCopy.of(t->"value", from).accept(to);
```

### FieldArrayCopy&lt;T&gt;　フィールド名配列指定
```Java
public static <T> Consumer<T> of(FieldArrayCopy<T> function, T t)
```
function が、コピーするフィールド名返して、t オブジェクトからコピーを行う Consumerを返す。

サンプル
```Java
public class Item{
   int value;
   String　name;
}
```
```Java
FieldArrayCopy.of(t->new String[]{ "value", "name" }, from).accept(to);
```

### FieldListCopy&lt;T&gt;　フィールド名リスト指定
```Java
public static <T> Consumer<T> of(FieldListCopy<T> function, T t)
```
function が、コピーするフィールド名返して、t オブジェクトからコピーを行う Consumerを返す。

サンプル
```Java
public class Item{
   int value;
   String　name;
}
```
```Java
FieldListCopy.of(t->List.of("value", "name"), from).accept(to);
```
