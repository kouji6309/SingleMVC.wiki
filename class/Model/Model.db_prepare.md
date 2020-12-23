
## 說明
準備 SQL 指令。[PDO::prepare](https://secure.php.net/manual/en/pdo.prepare.php) 的別名。

使用 ```:name``` 表示要綁定的具名參數，使用 ```?``` 表示要綁定的匿名參數。

<br>

## 原型
```php
protected db_prepare(string $statement) : PDOStatement
```

#### 參數
* ###### statement
  SQL 指令。

#### 回應
* 物件：SQL 準備結果。
* 布林：```false```，沒有連線或執行失敗。

<br>

## 應用
準備指令並執行
```php
$this->db_prepare('INSERT INTO `users` (`id`, `name`) VALUES (?, ?);');
$this->db_bind([1, 'kouji']);
$this->db_insert();
```
