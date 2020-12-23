
## 說明
取得或設定 [Session](https://www.php.net/manual/en/book.session.php)。[SingleMVC::session](SingleMVC#session) 的別名。

內部會反覆呼叫 [session_start](https://www.php.net/manual/en/function.session-start.php) 和 [session_write_close](https://www.php.net/manual/en/function.session-write-close.php) 來開啟與寫入 Session，以避免 [Session Locking](https://www.php.net/manual/en/features.session.security.management.php#features.session.security.management.session-locking)

<br>

## 原型
```php
session(string $key, mixed $value = null) : mixed
```

#### 參數
* ###### key
  索引名稱。

* ###### value
  若有此參數，則將指定的索引設定為此值。  
  若無則取得指定索引的值

#### 回應
* 任意：符合 ```key``` 的內容。
* 布林：設定是否成功。

<br>

## 應用
設定單一個 Session
```php
session('user', ['username' => 'kouji']);
```
<br>

設定多層的 Session
```php
session(['user', 'name'], '吼兒');
```
<br>

取得 Session
```php
$user = session('user');
```
<br>

取得多層的 Session
```php
$username = session(['user', 'username']);
```
