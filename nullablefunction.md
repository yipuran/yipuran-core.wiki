# NullableFunction&lt;T, R&gt;
* null を返す可能性のあるFunction の結合を考慮した最終の要求値指定を簡潔にする。
###### 使用サンプル
```java
import lombok.Data;
@Data
public class Bucket{
   private Drink drink;
}

import lombok.Data;
@Data
public class Drink{
   private String name;
}
```
```java
Function<Bucket, Drink> f1 = Bucket::getDrink;
Function<Drink, String> f2 = Drink::getName;
```
```java
String name = NullableFunction.bind(f1, f2).apply(bucket);
```
```java
String name = f1.andThen(Drink::getName, ()->"Drink name is null").apply(bucket);
```

##### static Function<T, R> bind(Function<T,V> before, Function<V,R> after)
- ２個の Function 実行を結合.前方Function結果が null の場合、null を返す
##### static Function<T, R> bind(Function<T,V> before, Function<V,R> after, R r)
- ２個の Function 実行を結合.前方Function結果が null の場合、引数で指定した値を返す。
##### static Function<T, R> bind(Function<T,V> before, Function<V,R> after, Supplier<R> sup)
- ２個の Function 実行を結合.前方Function結果が null の場合、Supplier引数の結果を返す。
##### default <V> Function<T, V> andThen(Function<? super R, ? extends V> after)
- 前方Function NULL発生対応として null を返す andThen オーバーライド
##### default <V> Function<V, R> compose(Function<? super V, ? extends T> before)
- 前方Function NULL発生対応として null を返す compose オーバーライド
##### default <V> Function<T, V> andThen(Function<? super R, V> after, V v)
- NULL発生時、結果値指定 andThen
##### default <V> Function<T, V> andThen(Function<? super R, V> after, Supplier<V> sup)
- NULL発生時、Supplier指定 andThen
##### default <V> Function<V, R> compose(Function<? super V, ? extends T> before, R r)
- NULL発生時、結果値指定 compose
##### default <V> Function<V, R> compose(Function<? super V, ? extends T> before, Supplier<R> sup)
- NULL発生時、Supplier指定 compose
