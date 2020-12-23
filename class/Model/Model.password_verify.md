
## 說明
驗證密碼與雜湊值。原生函數 [password_verify](https://secure.php.net/manual/en/function.password-verify.php) 的別名。

<br>

## 原型
```php
protected static password_verify(string $password, string $hash) : bool
```

#### 參數
* ###### password
  輸入的密碼。

* ###### hash
  雜湊值。

#### 回應
密碼是否正確。

<br>

## 應用
驗證密碼的雜湊
```php
$hash = '$2y$12$MA5FTZM12oyA/VEDL3m0eunVCo2FwuHcHE9dgLvA0PyjjXKKUfe0u';
if (self::password_verify('password', $hash)) {
    return '密碼正確';
} else {
    return '密碼錯誤';
}
```
