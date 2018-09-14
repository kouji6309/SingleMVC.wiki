## 說明
開始交易，[PDO::beginTransaction](https://secure.php.net/manual/en/pdo.begintransaction.php) 的別名。一般與 [db_commit](Model.db_commit) 和 [db_rollBack](Model.db_rollBack) 一起使用。

<br>

## 原型
```php
protected bool db_begin();
```

#### 參數
無

#### 回應
成功或失敗

<br>

## 應用
執行交易並確認
```php
$this->db_begin();

$this->db_prepare('INSERT INTO `users` (`id`, `name`) VALUES (:id, :name);');
$this->db_bind([':id' => 1, ':name' => 'kouji']);
if ($this->db_insert() === false) {
    $this->db_rollBack();
    return;
}

$this->db_commit();
```
