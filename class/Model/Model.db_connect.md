
## 說明
連線 SQL 資料庫。可覆寫成自己的連線方式。

本方法會被每個資料庫方法呼叫，檢查 [$db_pdo](Model.db_pdo) 是否可用，確認有連線各方法才會繼續執行。

<br>

## 原型
```php
protected db_connect() : bool
```

#### 參數
無。

#### 回應
是否已連線。

<br>

## 應用
檢查是否連線
```php
if ($this->db_connect()) {
    output('text', '連線成功');
} else {
    output('text', '尚未連線');
}
```
<br>


自訂連線，覆寫原有的方法
```php
protected function db_connect() {
    try {
        if (self::$db_pdo == null) {
            self::$db_pdo = new PDO('sqlite:'.ROOT.DS.'data.sqlite3');
        }
    }
    catch (Exception $ex) { }
    return self::$db_pdo != null;
}
```
