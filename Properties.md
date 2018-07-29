# Properties 使用のサポート
Properties の参照に対して読込先指定、複数の properties ファイルへの対応をサポートする

## org.yipuran.provider.IPropertiesProvider
## org.yipuran.provider.PropertiesProvider
## org.yipuran.provider.PropertiesProviderModule
これらは、Properties 読込機能の提供を約束するプロバイダの定義と guice インジェクションを定義している。
##### IPropertiesProvider
IPropertiesProvider は プロパティの読込みがファイルIO Exception の リスクが付きまとうので、com.google.inject.throwingproviders.CheckedProvider を継承している。
 このインターフェースで
プロパティ名アノテーションバインド連結 com.google.inject.name.Named 作成
**namedProp()** メソッドと
文字セットアノテーションバインド連結 com.google.inject.name.Named 作成  
**namedCharset()** メソッドを定義しいている。

（例）"sample.properties" を UTF-8 で読み込む IPropertiesProvider の場合
```Java
Injector injector = Guice.createInjector(new AbstractModule(){
    ＠Override
    protected void configure(){
        binder().bind(String.class).annotatedWith(IPropertiesProvider.namedProp()).toInstance("sample");
        binder().bind(String.class).annotatedWith(IPropertiesProvider.namedCharset()).toInstance("UTF-8");
        binder().bind(IPropertiesProvider.class).to(PropertiesProvider.class);
    }
});
// IPropertiesProvider の get() で Properties を取得可能になる
```
プロパティ名(.properties より前の部分）の指定であってプロパティファイルパスの指定ではない。

**PropertiesProviderModule**を使って、
```Java
Injector injector = Guice.createInjector(new PropertiesProviderModule("sample"));
```
で済ませることができる。
**PropertiesProviderModule を使用すると自動的にIPropertiesProvider の実装は、PropertiesProvider が使用されるようにインジェクトされる。**

org.yipuran.provider.* これらの Properties の機能は、いずれも１つのＪＶＭ内で１いずれも１つのＪＶＭ内で１つのプロパティファイルを想定したバインド定義のインジェクションを提供するもので、
複数にプロパティファイルについては、別のパッケージにある
**org.yipuran.env.PropertyInject**
**org.yipuran.env.PropertyBindModule**
 を使用する

## org.yipuran.env.PropertyInject
## org.yipuran.env.PropertyBindModule

##### org.yipuran.env.PropertyInject
PropertyBindModule を使用したProperties変数へのインジェクトを約束する アノテーション。
このアノテーションで、プロパティ名(.properties より前の部分）の指定をすることできて
* 指定しない　→　PropertyBindModule コンストラクタで指定する プロパティ名 だけ Properties を読み込める
* 指定する　→　PropertyBindModule コンストラクタ指定に関係なく、PropertyInject で指定する プロパティ名 を読み込める。

つまり、、、
```Java
@Inject @PropertyInject private Properties prop;
```
に対して、
```Java
Injector injector = Guice.createInjector(new PropertyBindModule("aaa"));
```
とすることで、aaa.properties を読んでPropertiesにインジェクトする。
propertiesファイルが見つからない場合、空のPropertiesがインジェクトされる。
コンストラクタ引数有無に関わらず、PropertyInject アノテーションでリソースキーを指定すると、
PropertyInject で指定したリソースキーが優先される
```Java
@Inject @PropertyInject("aaa") private Properties prop;
```
→ **new PropertyBindModule() 実行、new PropertyBindModule("bbb") 実行でも**
aaa.properties を読込もうとする。

### 複数の properties ファイルの読込み
PropertyInject と、PropertyBindModule を使用すれば、以下のように複数の properties ファイルを読込みませることができる。

（例）
```Java
public class LogicImpl implements Logic{
   @Inject @PropertyInject("aaa") private Properties propA;
   @Inject @PropertyInject("bbb") private Properties propB;

   @Override
   public String getValue(String key){
      return Optional.ofNullable(propA.getProperty(key)).orElse(propB.getProperty(key, ”not value”));
   }
}
```
 これをバインド定義するのは、**PropertyBindModule** を使用すること。
```Java
Injector injector = Guice.createInjector(new PropertyBindModule());
```

### ファイルのパスを指定した properties ファイルの読込み
IPropertiesProvider を実装するクラスの定義
```Java
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.util.Properties;
import javax.inject.Inject;
import javax.inject.Named;
import org.yipuran.provider.IPropertiesProvider;

public class SampleProvider implements IPropertiesProvider{
   @Inject @Named("PROPNAME") private String propertyName;
   @Inject @Named("ResourcePath") private String resourcePath;

   @Override
   public Properties get() throws IOException{
      Properties prop = new Properties();
      try(InputStream in = new FileInputStream(resourcePath + "/" + propertyName + ".properties")){
         prop.load(in);
      }
      return prop;
   }
}
```
この SampleProvider を sample.properties のパスをインジェクションさせる
```Java
Injector injector = Guice.createInjector(new AbstractModule(){
   @Override
   protected void configure(){
      binder().bind(String.class).annotatedWith(IPropertiesProvider.namedProp()).toInstance("sample");
      binder().bind(String.class).annotatedWith(Names.named("ResourcePath"))
         .toInstance(ClassLoader.getSystemClassLoader().getResource(".").getPath());
      binder().bind(IPropertiesProvider.class).to(SampleProvider.class);
   }
});
```
作成した Injector により、
```Java
@Inject   IPropertiesProvider provider
```
 の　provider は、get() で読み込んだ Properties を取得できる。
