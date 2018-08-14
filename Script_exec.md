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
BiConsumer で結果標準出力と標準エラー出力を処理する。
例外捕捉は全て標準エラー出力として受け取る。
**java.lang.Process の exitValue()** 結果をメソッドの戻り値とする。


BiConsumer は、標準出力、標準エラー出力を String で受け取る実行方法と
InputStream(byte単位のストリーム）で受け取る実行方法の２通りのメソッドがある。
以下のサンプルは、**run(Supplier, BiConsumer) メソッド** でString で受け取るメソッド
BiConsumer がInputStream　のメソッドは、 **runStream(Supplier, BiConsumer) メソッド**

BiConsumer のラムダが実行された後に、Process 実行結果を得る＝すなわちメソッドが返ってくる。
```java
int sts = ScriptExecutor.run(()->"python /usr/local/app/myapp.py", (t, e)->{
    System.out.println("stdout : " + t );
    System.out.println("stderr : " + e );
});
```
スクリプト起動後、入力を必要とするスクリプトを実行する場合は、全ての入力テキストを与える Supplier&lt;Collection&lt;String&gt;&gt; か、入力テキストを読み取る InputStream を指定して実行する。
```java
int sts = ScriptExecutor.run(()->"python"
, ()->Arrays.asList("print(\"Hello Python\")\n", "exit()\n")
, (t, e)->{
   System.out.println("stdout : " + t );
   System.out.println("stderr : " + e );
});
```
