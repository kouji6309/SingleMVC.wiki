
## 說明
取得資料。通常都在 [db_prepare](Model.db_prepare) 或 [db_bind](Model.db_bind) 之後執行。

<br>

## 原型
```php
protected db_select(bool $force_array = false) : array
```

#### 參數
* ###### force_array
  單筆資料仍傳回二維陣列。

#### 回應
* 陣列：查詢結果。
* 布林：```false```，沒有連線或執行失敗。

<br>

## 應用
取得資料
```php
$this->db_prepare('SELECT * FROM `users`;');
$users = $this->db_select(true);
```
