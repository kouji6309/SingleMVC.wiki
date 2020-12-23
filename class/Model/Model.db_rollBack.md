
## 說明
復原交易，[PDO::rollBack](https://secure.php.net/manual/en/pdo.rollback.php) 的別名。一般與 [db_begin](Model.db_begin) 和 [db_commit](Model.db_commit) 一起使用。

<br>

## 原型
```php
protected db_rollBack() : bool
```

#### 參數
無。

#### 回應
成功或失敗。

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
