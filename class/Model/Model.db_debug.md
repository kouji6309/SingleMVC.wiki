
## 說明
取得除錯資訊。需要 [$db_statement](Model.db_statement) 有物件才可執行。

<br>

## 原型
```php
protected db_debug() : string
```

#### 參數
無。

#### 回應
* 字串：錯誤資訊。
* 布林：```false```，執行失敗。

<br>

## 應用
傾印除錯資訊
```php
dump($this->db_debug());
```
