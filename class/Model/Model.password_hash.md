
## 說明
建立密碼的雜湊值。原生函數 [password_hash](https://secure.php.net/manual/en/function.password-hash.php) 的別名。

SingleMVC 使用 PHP 預設加密演算法和 12 的難度。

<br>

## 原型
```php
protected static password_hash(string $password) : string
```

#### 參數
* ###### password
  原始密碼。
  

#### 回應
密碼的雜湊值。

<br>

## 應用
計算密碼的雜湊
```php
$hash = self::password_hash(input('password'));
```
