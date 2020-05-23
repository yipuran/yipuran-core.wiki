# Java9 dropWhile と takeWhile を Java8 で代用

## org.yipuran.util.StreamExtra

操作したい Stream を指定して生成する  org.yipuran.util.StreamExtra で dropWhile の処理を行う。<br/>
StreamExtra クラスは、通常Stream操作をしたら再利用できないStreamをあたかも再利用できるかのように、StreamExtra内部で、List として抱えこむようになっており抱え込んだ List から Stream生成して目的の dropWhile 、 takeWhile をするようになっている。<br/>
この内部に List を抱え込むのではなく、static メソッドで Stream を指定して１回限りの本来のStreamの処理をすることも可能である。

### Stream&lt;T> dropstream(Predicate<? super T> predicate)
#### Java9 dropWhile 代用（インスタンスメソッド）
サンプル
```java
List<Integer> list = Stream.iterate(1, i->i+1).limit(10).collect(Collectors.toList());
List<Integer> results = StreamExtra.of(list.stream()).dropstream(i->i < 4).collect(Collectors.toList());

System.out.println(results);
```
結果
```json
[4, 5, 6, 7, 8, 9, 10]
```
StreamExtra インスタンスの再利用
```java
List<Integer> list = Stream.iterate(1, i->i+1).limit(10).collect(Collectors.toList());
StreamExtra<Integer> stx = StreamExtra.of(list.stream());
List<Integer> result2 = stx.dropstream(i->i < 5).collect(Collectors.toList());
List<Integer> result3 = stx.dropstream(i->i < 8).collect(Collectors.toList());

System.out.println(result2);
System.out.println(result3);
```
結果
```json
[5, 6, 7, 8, 9, 10]
[8, 9, 10]
```


### Stream&lt;T> dropstream(Stream&lt;T> stream, Predicate<? super T> predicate)
#### Java9 dropWhile 代用（static メソッド）
```java
List<Integer> list = Stream.iterate(1, i->i+1).limit(10).collect(Collectors.toList());
List<Integer> result4 = StreamExtra.dropstream(list.stream(), i->i < 4).collect(Collectors.toList());

System.out.println(result4);
```
結果
```json
[4, 5, 6, 7, 8, 9, 10]
```




### Stream&lt;T> whilestream(Predicate<? super T> predicate)
#### Java9 takeWhile 代用（インスタンスメソッド）
サンプル
```java
List<Integer> list = Stream.iterate(1, i->i+1).limit(10).collect(Collectors.toList());
List<Integer> results = StreamExtra.of(list.stream()).whilestream(i->i < 4).collect(Collectors.toList());

System.out.println(results);
```
結果
```json
[1, 2, 3]
```
StreamExtra インスタンスの再利用
```java
List<Integer> list = Stream.iterate(1, i->i+1).limit(10).collect(Collectors.toList());
StreamExtra<Integer> stx = StreamExtra.of(list.stream());
List<Integer> result2 = stx.whilestream(i->i < 5).collect(Collectors.toList());
List<Integer> result3 = stx.whilestream(i->i < 8).collect(Collectors.toList());

System.out.println(result2);
System.out.println(result3);
```
結果
```json
[1, 2, 3, 4]
[1, 2, 3, 4, 5, 6, 7]
```


### Stream&lt;T> whilestream(Predicate<? super T> predicate)
#### Java9 takeWhile 代用（ static メソッド）
```java
List<Integer> list = Stream.iterate(1, i->i+1).limit(10).collect(Collectors.toList());
List<Integer> result4 = StreamExtra.whilestream(list.stream(), i->i < 4).collect(Collectors.toList());

System.out.println(result4);
```
結果
```json
[1, 2, 3]
```
