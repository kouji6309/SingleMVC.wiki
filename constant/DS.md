
## 說明
資料夾分隔符號 ```DIRECTORY_SEPARATOR``` 的縮寫。在 Windows 系統中為 ```\```，在 Uinx 系統中為 ```/``` 。

<br>

## 應用
1. 通常和 [ROOT](ROOT) 一併使用在檔案系統時，例如讀取檔案
```php
$data = file_get_contents(ROOT.DS.'data'.DS.'file.txt');
```
<br>

2. 定義其他目錄，如 [COOKIE_DIR](COOKIE_DIR) 和 [DEBUG_DIR](DEBUG_DIR)
```php
define('COOKIE_DIR', ROOT.DS.'cookie');
define('DEBUG_DIR', ROOT);
```
<br>

3. 另一個用途是在畫面中顯示資料夾路徑
```php
<div>原始碼目錄: <?=ROOT.DS.'source'.DS;?></div>
```
