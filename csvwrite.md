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
#### UTF-8 BOM付きのＣＳＶ出力方法
org.yipuran.csv パッケージ CsvCreator では、BOM出力機能は提供されるわけでなく、
CsvCreator の createを実行する前で **org.yipuran.util.BOMfunction** を使用して出力すことになる。
```java
List<String[]> list = new ArrayList<>();
```
```java
CsvCreator c = ()->()->list;
```
BOMfunction.push の実行
```java
try(OutputStream out = new FileOutputStream("sample.csv")){
   BOMfunction.push(out);
   c.create(out, "MS932");
}catch(Exception e){
   e.printStackTrace();
}
```


---
#### [ＣＳＶ読込み](csvread)
