# Java8 までの使用で Java9以上が許されていない環境での正規表現Stream

## org.yipuran.regex.MatcherItrator

サンプル
```java
String string = " abc_def_ghi_..";

StreamSupport.stream(new MatcherItrator(Pattern.compile("[a-z]+").matcher(string)), false)
.forEach(System.out::println);
```
結果
```
abc
def
ghi
```

## org.yipuran.regex.MatcherStream
サンプル
```java
String string = " abc_def_ghi_..";

MatcherStream.find(Pattern.compile("[a-z]+"), string).forEach(System.out::println);
```
結果
```
abc
def
ghi
```

MatchResult の Stream を取得する　
サンプル
```java
MatcherStream.findMatches(Pattern.compile("[a-z]+"), string).forEach(r->{
	 System.out.println(r.group()+" "+r.start());
});
```
結果
```
abc 1
def 5
ghi 9
```
---
#### [正規表現ユーティリティ](RegExpress)
