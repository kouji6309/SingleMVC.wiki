
## 說明
更新資料。此方法亦可用來刪除資料。通常都在 [db_prepare](Model.db_prepare) 或 [db_bind](Model.db_bind) 之後執行。

<br>

## 原型
```php
protected db_update() : int
```

#### 參數
無。

#### 回應
* 整數：異動的列數。
* 布林：```false```，沒有連線或執行失敗。

<br>

## 應用
更新資料
```php
$this->db_prepare('UPDATE `users` SET `id` = :n_id WHERE `id` = :o_id ;');
$this->db_bind([':n_id' => 2, ':o_id' => 1]);
$count = $this->db_update();
```
