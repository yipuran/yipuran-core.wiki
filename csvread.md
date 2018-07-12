## ＣＳＶ読込み
## ＣＳＶヘッダ有り読込み：readメソッド
**org.yipuran.csv.CsvStreamProcessor** を BiConsumer が実行する。
ヘッダの列名をキーで列インデックス（０～ｎ）をのMapと行番号とＣＳＶ行である List&lt;String&gt;のkey-valueである **org.yipuran.util.SimplePair<Integer, List<String>>** が
 BiConsumer の引数である。
```java
CsvStreamProcessor  processor = new CsvStreamProcessor();
processor.read(new InputStreamReader(in, "MS932"), (m, p)->{
   // 行番号：SimplePair から取得する行番号：ヘッダの次の行を１としてカウント
   int lineno =  p.getKey();
   // ヘッダ "a" の列を取得
   String value =  p.getValue().get(m.get("a"));
});
```
（注意）空列＝空文字で読み込まれる。
## ＣＳＶヘッダ無し読込み：readNoheaderメソッド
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
## BOM付きＣＳＶヘッダ有り読込み：readWithUTF8_BOM メソッド
ヘッダ読込みは、BOM付きとして読み込まれて結果取得する先頭のＣＳＶヘッダキーは BOMが予め除去されたヘッダを受け取ることができる。
読込みI/O の InputStreamReader は、UTF-8 が指定されてなければ、ParseException をスローする
メソッドの引数パラメータは、readメソッドと同じ。

ヘッダ無しの UTF-8 BOM付きの読込みは、CsvLineProcessor の readNoheader で指定する CsvLineProcessor のラムダ式の中で、
先頭行、先頭列の文字列に対して、**org.yipuran.util.BOMfunction のBOM除去メソッド**を実行する
```java
CsvStreamProcessor  processor = new CsvStreamProcessor();
processor.readNoheader(new InputStreamReader(in, "UTF-8"), (n, l)->{
    // n = 行番号
    // l = １行の Line<String>
    if (n==1){
      String first = BOMfunction.chop(l.get(0));
    }else{
      String first = l.get(0);
    }
});
```


---
#### [ＣＳＶ書込み](csvwrite)
#### [Wiki-yiuran-core](Home)
