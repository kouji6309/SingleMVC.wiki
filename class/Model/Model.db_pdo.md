
## 說明
取得或設定 PDO 物件。網站中所有繼承 [Model](Model) 的物件將共用連線。

多數情況下，都不需要去存取這個物件，除非是要使用非框架提供的功能，或是[自訂連線](Model.db_connect)。

此物件為靜態物件，需於子類別中用 ```self::$db_pdo``` 存取。

<br>

## 原型
```php
protected static $db_pdo : PDO
```
<br>

## 應用
使用 SingleMVC 未提供的功能
```php
$error = self::$db_pdo->errorCode();  // 取得錯誤碼
```
<br>
