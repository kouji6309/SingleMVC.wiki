
## 說明
取得或設定 Cookie。[SingleMVC::cookie](SingleMVC#cookie) 的別名。

前兩參數使用方式與 [SingleMVC::session](SingleMVC#session) 相同，剩餘參數與內建函數 [setcookie](https://www.php.net/manual/en/function.setcookie.php) 相同，請參考連結文件。

<br>

## 原型
```php
cookie(
    string $key,
    mixed $value = null,
    mixed $expires = 0,
    string $path = '',
    string $domain = '',
    bool $secure = false,
    bool $httponly = false
) : mixed
```

#### 參數
* ###### key
  索引名稱。
  
* ###### value
  若有此參數，則將指定的索引設定為此值。  
  若無則取得指定索引的值
  
* ###### expires
  逾時時間
  
* ###### path
  路徑
  
* ###### domain
  網域
  
* ###### secure
  需使用加密連線

* ###### $httponly
  限制HTTP存取


#### 回應
* 字串：符合 ```key``` 的內容。
* 布林：設定是否成功。
