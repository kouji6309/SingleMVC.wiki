
SingleMVC 簡化了一系列 [cURL](https://www.php.net/manual/en/book.curl.php) 操作，模組繼承 [Model](Model) 後即可使用，包含了以下四個方法：

* 執行請求 [request](Model.request)
* 建立請求 [request_async](Model.request_async)
* 執行多個請求 [request_run](Model.request_run)
* 解析回應 [request_parse](Model.request_parse)

此功能主要是處理 HTTP/HTTPS 協定，其餘如 FTP/telnet 等協定，仍需自行呼叫 [cURL](https://www.php.net/manual/en/book.curl.php) 相關函數。四個皆為靜態方法，使用時用 ```self::``` 呼叫。下面說明一些基本用法。

<br>

## 單一請求

使用 ```GET``` 請求，簡單傳入網址即可；若有 Query 參數，可加在後面。
```php
// 一般請求
$html = self::request('https://www.example.com/');

// 有參數
$html = self::request('https://www.example.com/', 'GET', [
    'key' => 'value'
]);
```

<br>

使用 ```POST``` 傳資料，若有 Query 參數，以索引 ```_GET``` 放在 ```option``` 參數裡面，更多選項可參考[這裡](Model.request)。
```php
// 一般請求
$html = self::request('https://www.example.com/', 'POST', [
    'key' => 'value'
]);

// URL 有參數
$html = self::request('https://www.example.com/', 'POST', [
    'key' => 'value'
], [
    '_GET' => [
        'get_key' => 'get_value'
    ]
]);
```

<br>

若需要取得 HTTP header，第五個參數傳入 ```true```
```php
$response = self::request('https://www.example.com/', 'GET', [
    'key' => 'value'
], [], true);
```

<br>

[request](Model.request) 會傳回執行結果，若要取得 cURL 物件，需改用 [request_async](Model.request_async)。

## 多個請求

若同時要做多個請求(類似多執行序)，需使用 [request_async](Model.request_async) 建立 cURL 物件，組合成陣列後，呼叫 [request_run](Model.request_run) 來執行。
```php
$chs = [];
for ($i = 1; $i <= 10; $i++) {
    $chs[] = self::request_async('https://www.example.com/api/news', 'GET', [
        'id' => $i
    ]);
}
$result = self::request_run($chs);
```

<br>

是否傳回 HTTP header 是執行時才決定，所以 [request_async](Model.request_async) 並不含 ```get_header``` 參數，[request_run](Model.request_run) 才有。

## Cookie 設定

一般情況下，每個請求都是獨立的，若請求有連續性，例如需要先登入，則需要用 Cookie 儲存會話 ID。使用此功能需要有地方儲存 Cookie，因此需要設定 [COOKIE_DIR](COOKIE_DIR)。通常會定義在 ```config.php``` 裡面。
```php
define('COOKIE_DIR', sys_get_temp_dir());
```

<br>

儲存 Cookie 時，可以選擇檔名，設定在 ```option``` 中的 ```Cookie-File```。記住連續的請求需使用同一個 Cookie 檔案才行。
```php
$cookie_file = 'www.example.com.tmp';

// 第一個請求
$html = self::request('https://www.example.com/login', 'POST', [
    'username' => 'user', 'password' => '********'
], [
    'Cookie-File' => $cookie_file
]);

// 第二個請求
$html = self::request('https://www.example.com/user/info', 'GET', [], [
    'Cookie-File' => $cookie_file
]);
```

---

cURL 的介紹到此結束，可以看其他框架提供的功能[資料庫](資料庫) 和[密碼函數](安全性)，詳細功能請看[這裡](Model)。
