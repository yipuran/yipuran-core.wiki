## ＣＳＶ読込み
## ＣＳＶヘッダ有り読込み
**org.yipuran.csv.CsvStreamProcessor** を BiConsumer が実行する。
ヘッダの列名をキーで列インデックス（０～ｎ）をのMapと行番号とＣＳＶ行である List&lt;String&gt;のkey-valueである **org.yipuran.util.SimplePair<Integer, List<String>>** が
 BiConsumer の引数である。
```java
CsvStreamProcessor  processor = new CsvStreamProcessor();
processor.readNoheader(new InputStreamReader(in, "MS932"), (m, p)->{
   // 行番号：ヘッダの次の行を１としてカウントされる
   int lineno =  p.getKey();
   // ヘッダ "a" の列を取得
   String value =  p.getValue().get(m.get("a"));
});
```
（注意）空列＝空文字で読み込まれる。
## ＣＳＶヘッダ無し読込み
**org.yipuran.csv.CsvLineProcessor** を使用する
```java
CsvStreamProcessor  processor = new CsvStreamProcessor();
processor.readNoheader(new InputStreamReader(in, "UTF-8"), (n, l)->{
    // n = 行番号
    // l = １行の Line<String>
    l.stream().forEach(e->{
       System.out.print("[" + e + "]");
    });
});
```
（注意）空列＝空文字で読み込まれる。

---
#### [ＣＳＶ書込み](csvwrite)
#### [Wiki-yiuran-core](Home)
