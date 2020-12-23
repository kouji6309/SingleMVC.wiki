
## 說明
檢查檔案是否可以載入。路徑結尾若不為 ```.php``` 將會自動加入 ```.php```。

在 SingleMVC 中被 [SingleMVC::require](SingleMVC.require) 用來做載入前的檢查。

<br>

## 原型
```php
public static require_check(string $file) : mixed
```

#### 參數
* ###### file
  檔案路徑。

#### 回應
* 字串：可以載入，檔案路徑。
* 布林：```false```，檔案不存在或無法讀取。

<br>

## 應用
檢查一個 PHP 檔案是否可以被載入
```php
if (($file = SingleMVC::require_check(SOURCE_DIR.DS.'config2.php'))) {
    require($file);
}
```
