# Mapキー自動チェック→リスト
## Map<K, List&lt;V>>
キーが存在しない場合、List を自動生成してList先頭に値（V）を格納<br/>
キーが存在する場合は、既存Listに、値（V）を追加する。

**MapListpush<K, V>**
```Java
Map<String, List<String>> map = new HashMap<>();
MapListpush<String, String> m = MapListpush.of(map);
m.accept("a", "A");
m.accept("a", "B");
```

## Map<K, Set&lt;V>>
キーが存在しない場合、Set を自動生成してSetに値（V）を格納<br/>
キーが存在する場合は、既存Setに、値（V）を追加する。

**MapSetpush<K, V>**
```Java
Map<String, Set<String>> map = new HashMap<>();
MapSetpush<String, String> m = MapSetpush.of(map);
m.accept("a", "A");
m.accept("a", "B");
```
MapSetpush.of は、２種類
```Java
/* Supplier<Set> 指定 */
MapSetpush<String, String> m = MapSetpush.of(map, TreeSet<String>::new);
```
```Java
/* Supplier<Set> 未指定＝HashSet 使用 */
MapSetpush<String, String> m = MapSetpush.of(map);
```
## Map<K, V[]>
キーが存在しない場合、配列を長さで生成して値（V）を先頭に格納<br/>
キーが存在する場合は、既存配列に、値（V）を追加する。<br/>
既存配列が既に埋まっている場合、追加はされずに無視される。

**MapArraypush<K, V>**
```Java
Map<String, String[]> map = new HashMap<>();
MapArraypush<String, String> m = MapArraypush.of(map, 3);
m.accept("a", "A");
m.accept("a", "B");
m.accept("a", "C");
m.accept("a", "D"); // → 4番目は無視される
```
