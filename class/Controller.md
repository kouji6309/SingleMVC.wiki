## 說明
控制器的基底類別。

<br>

## 原型
```php
abstract class Controller extends AutoLoader { }
```
<br>

## 應用
建立請求的進入點，路由設定請參考[這裡](路由)，REST用法參考[這裡](REST)
```php
class welcome extends Controller {
    public function index() {
        output('text', 'Hello World');
    }

    public function data_post() {
        ourput('json', ['msg' => 'ok']);
    }
}
```
<br>
