# HttpClient

**org.yipuran.http.HttpClient**

**org.yipuran.http.HttpClientBuilder**

## Gsonを使用した JSON 送受信サンプル
送受信のラムダに、org.yipuran.function.ThrowableConsumer を使用する
```java
HttpClient client = HttpClientBuilder.of("http://xxxx/xxxx/xxxx")
   .method("POST")
   .contentType("application/JSON; charset=utf-8")
   .build();

client.execute(ThrowableConsumer.of(out->{
   // TODO OutputStream   JSON 送信
   try(JsonWriter writer= new JsonWriter(new OutputStreamWriter(out, StandardCharsets.UTF_8))){

      //writer.setIndent("  ");

      writer.beginObject();
      writer.name("name").value("Uranus");
      writer.name("delete").value(false);

      writer.name("roles").beginArray();
      for(int i=0; i < 3; i++) {
         writer.beginObject();
         writer.name("scale").value(i + 100);
         writer.endObject();
      }
      writer.endArray();
      writer.endObject();

      writer.flush();
   }
}, (out, x)->{
   // TODO 送信例外捕捉
   x.printStackTrace();
}), (contenttype, m)->{
   // TODO String contenttype , Map<String, List<String>>

}, ThrowableConsumer.of(in->{
   // TOSO 受信 InputStream → JSON
   Gson gson = new GsonBuilder().serializeNulls().create();
   Map<String, Object> map = gson.fromJson(new InputStreamReader(in, StandardCharsets.UTF_8)
                                          , new TypeToken<Map<String, Object>>(){}.getType());

}, (in, x)->{
   // TODO 受信例外捕捉
   x.printStackTrace();
}));

```
