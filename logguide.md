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
## Java9 以降の Google guice 使用で発生する警告ログ
```
WARNING: Illegal reflective access by com.google.inject.internal.cglib.core.$ReflectUtils$1
```
の警告ログを抑制するために、**org.yipuran.util.ReflectIllegalaccess** で、quiet​() メソッドが存在する。
Guice Injector 生成の前で call することで Fieldリフレクション時の警告を抑制します。
