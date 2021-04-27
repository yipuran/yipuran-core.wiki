# yipuran-core Wiki

## Javadoc
[yipuran-core-doc.zip](https://github.com/yipuran/yipuran-core/files/6170032/yipuran-core-doc.zip)

## ログについて、
SL4J を yipuran-core では使用して、依存関係 pom.xml に記述しています。
logback までは依存の指定をしていません。

##### SL4J + logback を使用する場合のサンプル
pom.xml に logback-core と logback-classic を追加
```xml
<dependency>
	<groupId>ch.qos.logback</groupId>
	<artifactId>logback-core</artifactId>
	<version>1.1.8</version>
</dependency>
<dependency>
	<groupId>ch.qos.logback</groupId>
	<artifactId>logback-classic</artifactId>
	<version>1.1.8</version>
</dependency>
```
## Java9 以降の Google guice 使用について
```
WARNING: Illegal reflective access by com.google.inject.internal.cglib.core.$ReflectUtils$1
```
の警告ログを抑制するために、**org.yipuran.util.ReflectIllegalaccess** で、quiet​() メソッドが存在する。
Guice Injector 生成の前で call することで Fieldリフレクション時の警告を抑制します。

## GenericBuilder&lt;T&gt;
```java
public class Item{
   public int id;
   public String name;
   public void setId(int id){
      this.id = id;
   }
   public void setName(Strin s){
      this.name = s;
   }
}
```
```java
Item item = GenericBuilder.of(Item::new)
            .with(Item::setId, 1).with(Item::setName, "uranus")
            .build();
```
## Fieldsetter
setter 有無や参照スコープに関係なく、フィールドに値をセット<br/>
例）name フィールドに 文字列 "uranus" をセット
```java
Fieldsetter.of((t, u)->"name").accept(item, "uran");
```
**Fieldsetter を使うと、GenericBuilderもsetter有無に関係なくセットできる**
```java
public class Some{
   private int id;
}
```
```java
Some some = GenericBuilder.of(Some::new)
.with(Fieldsetter.of((t, u)->"id"), 1002)
.build();
```

## Fieldgetter
getter 有無や参照スコープに関係なく、フィールドの値を取得する。<br/>
Fieldgetter 実行で cast が必要であるが継承元フィールドでも取得が可能
```java
int id = (int)Fieldgetter.of(t->"id").apply(some);
```

## ApplyConsumer&lt;T, U&gt;
Function apply の実行結果で Biconsumer accept を実行する。
例）Baseクラスが持つ値を Itemクラスにセットする
```java
Base base;
Iten item;
//
ApplyConsumer.of(Base::getId, Item::setId)
.and(Base::getName, Item::setName)
.and(Base::getDate, Item::setDate)
.accept(base, item);
```

## AcceptFunction&lt;T, U&gt;
BiConsumer として accept 実行した結果を Function&lt;T, T&gt;として生成する。
例）Optional の map を利用してインスタンス生成から属性値セットまで実行する
```java
Foo foo = Optional.of(new Foo())
        .map(AcceptFunction.of(Foo::setId, 1001))
        .map(AcceptFunction.of(Foo::setName, "Yip"))
        .map(AcceptFunction.of(Foo::setLocate, "Tokyo"))
　      .get();
```
### [NullableFunction&lt;T, R&gt;　の説明リンク](nullablefunction)

### ファイルコレクション
PATH指定の配下のファイルツリーをコレクションとして収集する。
**org.yipuran.file.FileCollection**
```java
FileCollection.of("/opt").scan().stream().forEach(f->{
   System.out.println(f.getAbsolutePath());
});
```

---
#### [グルーピング・コレクション](mapcollections)
#### [Properties](Properties)
#### [スクリプト実行](Script_exec)
#### [複数ソート](sorting)
#### [順列・組み合わせ](pch)
#### [Java9 dropWhileとtakeWhile をJava8で代用](dropAndTakeStream)
#### [正規表現Streamの処理](regexstream)
#### [正規表現ユーティリティ](RegExpress)
#### [HttpClient](httpclient)
