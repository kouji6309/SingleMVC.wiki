
## 說明
插入資料。通常都在 [db_prepare](Model.db_prepare) 或 [db_bind](Model.db_bind) 之後執行。

<br>

## 原型
```php
protected db_insert() : mixed
```

#### 參數
無。

#### 回應
* 字串：最後插入的編號。
* 整數：插入的列數。
* 布林：```false```，沒有連線或執行失敗。

<br>

## 應用
插入資料
```php
$this->db_prepare('INSERT INTO `users` (`id`, `name`) VALUES (?, ?);');
$this->db_bind(1, 1, PDO::PARAM_INT);
$this->db_bind(2, 'kouji');
$id = $this->db_insert();
```
