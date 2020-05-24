# 正規表現ユーティリティ org.yipuran.regex.RegExpress
| static method | 説明 |
|:--------------|:---------------------|
| matchToStream | 正規表現マッチ結果 Stream&lt;String> を取得  |
| findMatches　 | 正規表現マッチ結果 Stream&lt;MatchResult> を取得 |
| results       | 正規表現マッチ文字列 Consumer 実行 |
| resultMatch  | 正規表現マッチ結果 MatchResult の Consumer実行 |
| resultMatch <sup>※1</sup> | 正規表現マッチ結果 MatchResult ＆カウンタの BiConsumer実行 |
| replace　　　 | 正規表現マッチに対して順に置換を BiFunction<String, Integer, String>　で実行|

※1：引数指定で Consumer と BiConsumer どちらかを実行する

### テスト素材
```java
String string = "12a fwd_639_e -7 u(8) ";
```
## Stream&lt;String> matchToStream(String regex, CharSequence input)
```java
RegExpress.matchToStream("[0-9]+", string).forEach(System.out::println);
```
結果
```
12
639
7
8
```

## Stream&lt;MatchResult> findMatches(String regex, CharSequence input)
```java
RegExpress.findMatches("[0-9]+", string)
.forEach(r->{
	System.out.print("start = "+r.start());
	System.out.print(" end = "+r.end());
	System.out.println(" : "+r.group());
});
```
結果
```
start = 0 end = 2 : 12
start = 8 end = 11 : 639
start = 15 end = 16 : 7
start = 19 end = 20 : 8
```

## void results(String regex, String input, Consumer&lt;String> c)
```java
RegExpress.results("[0-9]+", string, System.out::println);
```
結果
```
12
639
7
8
```


## void resultMatch(String regex, String input, Consumer&lt;MatchResult> c)
```java
RegExpress.resultMatch("[0-9]+", string, r->{
  System.out.print("start = "+r.start());
  System.out.print(" end = "+r.end());
  System.out.println(" : "+r.group());
});
```
結果
```
start = 0 end = 2 : 12
start = 8 end = 11 : 639
start = 15 end = 16 : 7
start = 19 end = 20 : 8
```


## void resultMatch(String regex, String input, BiConsumer<MatchResult, Integer> c)
```java
RegExpress.resultMatch("[0-9]+", string, (r, i)->{
	System.out.print("index = "+i);
	System.out.print(" start = "+r.start());
	System.out.print(" end = "+r.end());
	System.out.println(" : "+r.group());
});
```
結果
```
index = 0 start = 0 end = 2 : 12
index = 1 start = 8 end = 11 : 639
index = 2 start = 15 end = 16 : 7
index = 3 start = 19 end = 20 : 8
```


## String replace(String regex, String input, BiFunction<String, Integer, String> f)
```java
String template = "a={0} b={1} c={2}";
List<String> rlist = Arrays.asList("ア", "イ", "ウ", "エ");

String result = RegExpress.replace("\\{[0-9]+\\}", template, (t, i)->rlist.get(i));
System.out.println(result);
```
結果
```
a=ア b=イ c=ウ
```

#### replace の第３引数 BiFunction<String, Integer, String>

```java
String result = RegExpress.replace("\\{[0-9]+\\}", template
	, (t, i)->{
		System.out.println("i="+i+"  t="+t);
		return rlist.get(i);
	}
);
```
結果
```
i=0  t={0}
i=1  t={1}
i=2  t={2}
```
