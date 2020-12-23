
## 說明
載入檔案。載入前會用 [SingleMVC::require_check](SingleMVC.require_check) 檢查。

在 SingleMVC 中被用來載入所有其他 PHP 檔案。

<br>

## 原型
```php
public static require(string $file) : mixed
```

#### 參數
* ###### file
  檔案路徑。

#### 回應
* 字串：成功載入，檔案路徑。
* 布林：```false```，檔案不存在或無法讀取。

<br>

## 應用
載入一個 PHP 檔案
```php
SingleMVC::require(SOURCE_DIR.DS.'config2.php');
```
