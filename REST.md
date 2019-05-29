
SingleMVC 提供了易用的方法來處理不同動作與 [RESTful](https://zh.wikipedia.org/zh-tw/表現層狀態轉換) API，這裡會檢查以下八個動作：  

* ```get```
* ```post```
* ```put```
* ```delete```
* ```head```
* ```connect```
* ```options```
* ```patch```

除了 ```get``` 以外，使用時僅需再 [進入點](控制器與路由#控制器) 後加上 ```_動作``` 即可。

<br>

## 範例

一般 ```GET``` 動作
```php
public function login() {
    output('header');
    output('auth/login');
    output('footer');
}
```

<br>

接收 ```POST``` 的資料
```php
public function login_post() {
    $user = input('username');
    $pass = input('password');

    // 做點什麼
}
```

<br>

處理有包含 ```GET``` 資料的 ```PUT``` 請求
```php
public function user_put() {
    $data = input();                // 取得 PUT 的資料
    $type = input('type', 'get');   // 指定取得 GET 的資料

    // 做點什麼
}
```

<br>

處理 ```DELETE``` 請求
```php
public function message_delete($msg_id = -1) {
    if ($msg_id != -1)
        // 做點什麼
    } else {
        output('json', ['status' => -1, 'message' => 'error']);
    }
}
```

<br>

---

接著查看[輸入輸出與視圖](輸入輸出與視圖)來了解取得輸入資料和輸出資料。
