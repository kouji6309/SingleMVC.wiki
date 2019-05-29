
## 說明
程式碼來源目錄，定義成 [ROOT](ROOT)/source。框架中搜尋與引入程式碼的來源。

<br>

## 應用
當腳本或檔案在 ```source``` 目錄中時，省去自己串目錄
```php
require_once(SOURCE_DIR.DS.'3rd'.DS.'excel.php');

// 相同於
require_once(ROOT.DS.'source'.DS.'3rd'.DS.'excel.php');
```
