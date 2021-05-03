# MapFunction<K, V>
Map参照キーに対する値の取得時、未登録キーの場合、Supplier で指定するインスタンスを返すことを約束する関数型インターフェース

## List のMapの使用例
```Java
Map<String, List<String>> map = new HashMap<>();
```
* 宣言
```Java
MapFunction<String, List<String>> mf = MapFunction.of(map, ArrayList::new);
```
* リストへの格納
```Java
mf.apply("A").add(12);
```
* リストのサイズ確認
 未登録キーで実行すれば新規の空List生成が生成されてサイズ０である。
```Java
int size = mf.apply("A").size();
```
※ applyの戻り値がキーにに対する登録済の List か、新規生成の空 List であるかが要点である。

## 配列のMapの使用例
```Java
Map<String, Integer[]> map = new HashMap<>();
```
* 宣言
```Java
MapFunction<String, Integer[]> mf = MapFunction.of(map, ()->new Integer[3]);
```
あるいは、
```Java
MapFunction<String, Integer[]> mf = MapFunction.of(map, ()->(Integer[])Array.newInstance(Integer.class, 3));
```
* 配列への格納
２番目に格納
```Java
mf.apply("A")[1] = 12;
```
※ applyの戻り値がキーにに対する登録済の 配列 か、新規生成の空 配列であるかが要点である。

### MapListpush , MapArraypush との違い、
**MapListpush や MapArraypush は、追加格納することだけに特化しているのに対して、MapFunction は未登録のキーでも安全にMapの値を操作させることを目的とするので、マップにあるリストなどのコレクションに対して追加以外の処理が可能である。**
