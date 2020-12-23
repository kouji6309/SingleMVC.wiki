
## 說明
執行 SQL 指令，第一個 [PDO::query](https://secure.php.net/manual/en/pdo.query.php) 的別名。可用來建立/刪除表格、設定屬性等。

<br>

## 原型
```php
protected db_query(string $statement) : PDOStatement
```

#### 參數
* ###### statement
  SQL 指令。

#### 回應
* 物件：SQL 執行結果
* 布林：```false```，沒有連線或執行失敗。

<br>

## 應用
執行一段 SQL
```php
$this->db_query('CREATE TABLE `users` (`id` int(11), `name` varchar(50));');
```

<br>

## 注意
本方法僅做執行 SQL 指令，並沒有做任何過濾，開發者需謹慎使用。
