# グルーピング・コレクション
Map<K, List&lt;V>> ,　Map<K, Set&lt;V>> ，　Map<K, V [ ] >　の生成を <br/>
Stream の Collectors.toMap や groupingBy 等で生成するのではなく、<br/>
初期生成から順に値をセットする場合にキーが存在しなければ、リスト初期生成が必要な煩雑さを<br/>
避ける為に以下のインターフェースを提供する。

## MapListpush<K, V>
accept(key, value); でkey存在自動チェックしてvalueをList初期生成処理を記述することなく
List のマップを生成する。
```java   
Map<String, List<String>> map = new HashMap<>();
MapListpush<String, String> m = MapListpush.of(map);
m.accept("a", "A");
m.accept("a", "B");
```

## MapSetpush<K, V>
```java   
Map<String, Set<String>> map = new HashMap<>();
MapSetpush<String, String> m = MapListpush.of(map);
m.accept("a", "A");
m.accept("a", "B");
m.accept("a", "B");
```
デフォルトは HashSet になるので、TreeSet にしたい場合は、Supplier を使用して
```java   
MapSetpush<String, String> m = MapListpush.of(map, TreeSet::new);
```
とする。

## MapArraypush<K, V>
配列の長さを指定して、キーに対する配列に順に値を格納する。<br/>
配列の長さを超えてしまう場合は、ArrayIndexOutOfBoundsException を発生させるのではなく無視される。
```java
Map<String, Integer[]> map = new HashMap<>();
MapArraypush<String, Integer> m = MapArraypush.of(map, 3);
m.accept("A", 1);
m.accept("A", 2);
m.accept("A", 3);
m.accept("A", 4);  // 配列長さ=3 を超えた場合は、ArrayIndexOutOfBoundsExceptionではなく無視される。
```
