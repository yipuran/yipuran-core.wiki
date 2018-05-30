## ＣＳＶ書込み
### １行String[] →　リストを用意
```java
List<String[]> list = new ArrayList<>();
```
List を **org.yipuran.csv.CsvCreator** の Supplier とする。
```java
CsvCreator c = ()->()->list;
```
### 出力実行
```java
try(OutputStream out = new FileOutputStream("sample.csv")){
   c.create(out, "MS932");
}catch(Exception e){
   e.printStackTrace();
}
```
**ダブルクォートで区切って出力する場合**
```java
c.createWithDblQuot(out, "MS932");
```

---
#### [ＣＳＶ読込み](csvread)
