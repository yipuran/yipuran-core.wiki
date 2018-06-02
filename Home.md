# yipuran-core の中から、、、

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

---
#### [ＣＳＶ読込み](csvread)
#### [ＣＳＶ書込み](csvwrite)
