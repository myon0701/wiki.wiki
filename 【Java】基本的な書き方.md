## Controller
- MVCモデルにおいてModelとViewの橋渡しをするもの。
- クライアントからの入力を View から受け取り、それをもとに Model に指示を伝えます。
- その後、Model から受け取った値を View に伝え、見た目に反映させます。
- MicroServicesを前提としているため、Controllerに対して解決できるパスは一つ？

- クラスの定義
```
@Controller
public class Controller {
    ...
}
```

- クラスの種類
  - Controller
  - RestController

    JSON や XML などを返す WebAPI 用の Controller などに使用する。

- @RequestMapping
このアノテーションを記述することで、クライアントからのリクエストに対して、<br>
メソッドやハンドラをマッピングする。

- @ResponseBody
View名の指定ではなく、stringをそのまま出力するアノテーション<br>
```
@Controller
public class HelloController{
    @RequestMapping("/")
    @ResponseBody
    public String hello(){
        return "hello everyone!";
    }
}
```

- Model and View （クラス）
Model と View 名を持つクラスです。<br>
View に対して渡す Model も同時に返すことができます。<br>
  - Modelには値を渡すことができる。
  - Modelで渡した値に応じて、出力内容を変えることができる。



■参考URL<br>
- Spring Boot解説第18回(基本編：Controllerとは)

https://qiita.com/TEBASAKI/items/267c261db17f178e33eb
- SpringにおけるModelとModelAndViewの違い

https://reasonable-code.com/model-modelandview/