## ＣＳＶ読込み
**org.yipuran.csv.Csvprocess**
### ＣＳＶヘッダ有り読込み：readメソッド
- Csvprocess でヘッダ行読込み Consumer と CSV行読込み、行番号と１行リストのBiConsumer が実行する。
- ヘッダ行読込み Consumerは、 １行を List&lt;String&gt; で、CSV行読込み BiConsumer の行番号は、１始まりで、１行分は、List&lt;String&gt; 読込む。
- ヘッダ行の各列をキーとして１行について Map<String, String>で読込む方法もある。

#### SJIS の CSV
```java
Csvprocess  process = new Csvprocess();
processor.read(new InputStreamReader(in, "MS932")
, h->{
　　// ｈ= List<String> ヘッダ行
}, (i, p)->{
   // i = CSV行番号：１始まり、ヘッダを除くため
   // p = １行の List<String>
});
```
#### UTF-8 の CSV
```java
Csvprocess process = new Csvprocess();
process.read(new InputStreamReader(in, StandardCharsets.UTF_8)
, h->{
　　// ｈ= List<String> ヘッダ行
}, (i, p)->{
   // i = CSV行番号：１始まり、ヘッダを除くため
   // p = １行の List<String>
});
```
**BOM付きＣＳＶ読込みは特別な処理をしなくても、CsvProcess は読込み可能である**


### ＣＳＶヘッダ無し読込み：readNoheaderメソッド
#### SJIS の CSV
```java
Csvprocess  process = new Csvprocess();
process.readNoheader(new InputStreamReader(in, "MS932"), (n, p)->{
    // n = 行番号（０始まり、インデックスとしてのカウント）
    // p = １行の List<String>
});
```
### UTF-8 の CSV
```java
Csvprocess  process = new Csvprocess();
process.readNoheader(new InputStreamReader(in, StandardCharsets.UTF_8), (n, p)->{
    // n = 行番号（０始まり、インデックスとしてのカウント）
    // p = １行の List<String>
});
```

### ヘッダ行の各列をキーとして１行について Map<String, String> の読込み
#### SJIS の CSV
```java
Csvprocess  process = new Csvprocess();
process.read(new InputStreamReader(in, "MS932"), (n, ｍ)->{
    // n = 行番号（１始まり、ヘッダを除くため）
    // m = １行の Map<String, String>
    m.entrySet().stream().forEach(e->{
      // e.getKey()    : ヘッダキー
      // e.getValue() ： 値
    });
});
```
#### UTF-8 の CSV
```java
Csvprocess  process = new Csvprocess();
process.read(new InputStreamReader(in, StandardCharsets.UTF_8), (n, m)->{
    // n = 行番号（１始まり、ヘッダを除くため）
    // m = １行の Map<String, String>
    m.entrySet().stream().forEach(e->{
       // e.getKey()    : ヘッダキー
       // e.getValue() ： 値
    });
});
```
## 空列の扱いについて、
ＣＳＶでカンマ区切り文字の連続、もしくは区切り文字の間は空白文字しかない列について、
**Csvprocess**　は以下のルールで 列が示すString オブジェクトにする。
### デフォルトコンストラクタで、Csvprocess生成
```java
Csvprocess c = new Csvprocess();
```
**空の列は、空文字 "" として、List&lt;String>に追加される。**

### NULL変換読込み指定コンストラクタで、Csvprocess生成
```java
Csvprocess c = new Csvprocess(true);
```
**空の列は、null として、List&lt;String>に追加される。**

false を指定するのは、デフォルトコンストラクタを呼ぶのと同じ

---
#### [ＣＳＶ書込み](csvwrite)
#### [Wiki-yiuran-core](Home)
