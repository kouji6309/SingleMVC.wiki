
## 說明
記錄除錯資訊。

若有定義 [DEBUG_DIR](DEBUG_DIR) ，則將會把訊息存入 ```DEBUG_DIR/debug.log```

<br>

## 原型
```php
debug(mixed $msg = '') : string
```

#### 參數
* ###### msg
  要記錄的訊息或資料。

#### 回應
紀錄的內容

<br>

## 應用
記錄一段訊息
```php
debug('開始執行');
```
<br>

記錄一些資料
```php
$data = ['name' => 'user01'];
debug('使用者資料');
debug($data);
```
