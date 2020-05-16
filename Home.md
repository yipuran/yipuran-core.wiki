# yipuran-core Wiki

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
setter だけが存在、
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
##### setter が存在しない **public** フィールドの時、
```java
public class Foo{
   public int id;
}
```
```java
Foo foo = GenericBuilder.of(Foo::new)
.with(ThrowableBiConsumer.of((t, u)->t.getClass().getDeclaredField("id").set(t, u)), 1001)
.build();
```
##### setter が存在しない **private** フィールドの時、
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


## org.yipuran.csv.CsvCreator
CSV作成用の列のリスト
```java
List<String[]> list = new ArrayList<>();
```
リストに格納して
```java
CsvCreator c = ()->()->list;
```
出力
```java
try(OutputStream out = new FileOutputStream("result.csv")){
   c.create(out, "MS932");
}catch(Exception e){
   e.printStackTrace();
}
```
ダブルクォート括りにする場合は、**create** の代わりに **createWithDblQuot**
```java
   c.createWithDblQuot(out, "MS932");
```
## ファイルコレクション
PATH指定の配下のファイルツリーをコレクションとして収集する。
**org.yipuran.file.FileCollection**
```java
FileCollection.of("/opt").scan().stream().forEach(f->{
   System.out.println(f.getAbsolutePath());
});
```
## gradle
build.gradle に書く
```
repositories {
    mavebCentral()
    maven { url 'https://github.com/yipuran/yipuran-core/mvn-repo'  }
}

dependencied {
    testCompile group: 'junit' , name: 'junit' , '4.12'
    compile 'org.yipuran.core:yipuran-core:4.17'
}
```

---
#### [ＣＳＶ読込み](csvread)
#### [ＣＳＶ書込み](csvwrite)
#### [Properties](Properties)
#### [スクリプト実行](Script_exec)
#### [複数ソート](sorting)
#### [順列・組み合わせ](pch)
#### [Mapキー自動チェック→リスト](mapnest)
