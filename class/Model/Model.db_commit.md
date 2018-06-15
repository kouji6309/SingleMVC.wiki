## 說明
提交交易，[PDO::commit](http://php.net/manual/en/pdo.commit.php) 的別名。

一般與 [db_begin](Model.db_begin) 和 [db_rollBack](Model.db_rollBack) 一起使用。

<br>

## 原型
```php
protected bool db_commit();
```

#### 參數
無

#### 回應
成功或失敗

<br>

## 應用
執行交易並確認
```php
try {
    $this->db_begin();

    $this->db_prepare('INSERT INTO `users` (`id`, `name`) VALUES (:id, :name)');
    $this->db_bind([':id' => 1, ':name' => 'kouji']);
    $this->db_insert();

    $this->db_commit();
}
catch (Exception $ex) {
    $this->db_rollBack();
}
```
