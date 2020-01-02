## ＣＳＶ読込み
**org.yipuran.csv.CsvProcess**
### ＣＳＶヘッダ有り読込み：readメソッド
- CsvProcess でヘッダ行読込み Consumer と CSV行読込み、行番号と１行リストのBiConsumer が実行する。
- ヘッダ行読込み Consumerは、 １行を List&lt;String&gt; で、CSV行読込み BiConsumer の行番号は、１始まりで、１行分は、List&lt;String&gt; 読込む。
### SJIS の CSV
```java
CsvProcess  process = new CsvProcess();
processor.read(new InputStreamReader(in, "MS932")
, h->{
　　// ｈ= List<String> ヘッダ行
}, (i, p)->{
   // i = CSV行番号：１始まり
   // p = １行の List<String>
});
```
### UTF-8 の CSV
```java
CsvProcess  process = new CsvProcess();
process.read(new InputStreamReader(in, StandardCharsets.UTF_8)
, h->{
　　// ｈ= List<String> ヘッダ行
}, (i, p)->{
   // i = CSV行番号：１始まり
   // p = １行の List<String>
});
```


## ＣＳＶヘッダ無し読込み：readNoheaderメソッド
### SJIS の CSV
```java
CsvProcess  process = new CsvProcess();
process.readNoheader(new InputStreamReader(in, "MS932"), (n, p)->{
    // n = 行番号
    // p = １行の List<String>
});
```
### UTF-8 の CSV
```java
CsvProcess  process = new CsvProcess();
process.readNoheader(new InputStreamReader(in, StandardCharsets.UTF_8), (n, p)->{
    // n = 行番号
    // p = １行の List<String>
});
```

**BOM付きＣＳＶ読込みは特別な処理をしなくても、CsvProcess は読込み可能である**


---
#### [ＣＳＶ書込み](csvwrite)
#### [Wiki-yiuran-core](Home)
