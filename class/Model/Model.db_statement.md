
## 說明
取得或設定 最後的 PDO 敘述。每個繼承 [Model](Model) 的物件各自擁有。

多數情況下，都不需要去存取這個物件，除非是要使用非框架提供的功能。

<br>

## 原型
```php
protected $db_statement : PDOStatement
```
<br>

## 應用
使用框架未提供的功能
```php
$this->db_statement->rowCount();  // 取得列數
```
<br>
