# スクリプトの実行
org.yipuran.util.process パッケージは、スクリプト実行のインターフェース＆クラスを提供しています。
## org.yipuran.util.process.ProcessExecutor
## org.yipuran.util.process.AbstractProcessExec
インターフェース ProcessExecutor の実装として抽象クラス AbstractProcessExec があります。
 このインターフェースと抽象クラスによる実装と, **後に記すScriptExecutor(ラムダスクリプト実行)**　が現在提供されています。

Runtime.getRuntime() インスタンスを生成して exec のパラメータ＝実行するスクリプト文字列は、
AbstractProcessExec の 抽象メソッド arrange() が返すように実装することになっています。
AbstractProcessExec を具象化したクラスが必須で実装を記述しなければならないのは、この arrange()メソッドだけで
スクリプト実行における、標準出力結果、標準エラー出力結果は、ProcessExecutor　で約束された参照メソッドがAbstractProcessExecで実装済なのでこれを呼び出します。
スクリプト起動後キー入力が必要な場合のため、スクリプトの実行メソッド **ProcessExecutor#exec** は省略パラメータであるところの引数に順に文字列　Strring を渡します。入力後の結果による if文分岐はサポートしません。

#### AbstractProcessExec 使用例
```java
public class Aprocess extends AbstractProcessExec{
   @Override
   public String arrange(){
       return "python foo.py";
   }
}
```
```Java
ProcessExecutor  a = new Aprocess();
// 実行  
int sts = a.exec();
if (sts==0){
    // OK
}else{
    // NG
}
// 標準出力結果
String stdout = a.getStdout();
// 標準エラー出力結果
String stderr = a.getStderr();
```
## org.yipuran.util.process.ScriptExecutor
プロセスとして実行するスクリプトをラムダ式、Supplier によるスクリプト実行から
以下、４種類のメソッドがある。

（１）Consumer&lt;String&gt; で結果標準出力と BiConsumer&lt;String, Throwable&gt; で標準エラー出力と例外捕捉を処理する。

（２）Consumer&lt;InputStream&gt; で結果標準出力と BiConsumer&lt;String, Throwable&gt; で標準エラー出力と例外捕捉を処理する。

（３）(1) に、実行するプロセスが入力を要求する場合の為に、 Supplier&lt;Collection&lt;String&gt;&gt; が追加されたメソッド、

（３）(2) に、実行するプロセスが入力を要求する場合の為に、 Supplier&lt;Collection&lt;String&gt;&gt; が追加されたメソッド、

ScriptExecutor実行の戻り値は **java.lang.Process の exitValue()** 結果をメソッドの戻り値とする。

サンプル

**run(Supplier&lt;String&gt;,　Consumer&lt;String&gt;, BiConsumer&lt;String, Throwable&gt;) メソッド**

```java
int sts = ScriptExecutor.run(()->"python /usr/local/app/myapp.py"
, t->{
    System.out.println("stdout : " + t );
}, (t, e)->{
    System.out.println("stderr : " + t );
    e.printStackTrace();
});
```

**run(Supplier&lt;String&gt;, Supplier&lt;Collection&lt;String&gt;&gt;,　Consumer&lt;String&gt;, BiConsumer&lt;String, Throwable&gt;) メソッド**

```java
int sts = ScriptExecutor.run(()->"python"
, ()->Arrays.asList("print(\"Hello Python\")\n", "exit()\n")
, t->{
    System.out.println("stdout : " + t );
}, (t, e)->{
   System.out.println("stderr : " + t );
   e.printStackTrace();
});
```

**runStream(Supplier&lt;String&gt;, Supplier&lt;Collection&lt;String&gt;&gt;,　Consumer&lt;InputStream&gt;, BiConsumer&lt;String, Throwable&gt;) メソッド**

```java
OutputStream out;

int sts = ScriptExecutor.runStream(()->"python sample.py"
, ()->()->Arrays.asList("A", "B").stream().map(e->e + "\n").collect(Collectors.toList())
, ThrowableConsumer.of(in->{
       byte[] b = new byte[1024];
       int len;
       while((len=inst.read(b, 0, b.length)) >= 0){
          out.write(b, 0, len);
       }
       out.flush();
       out.close();
}), (t, e)->{
   System.out.println("stderr : " + t );
   e.printStackTrace();
});
```
