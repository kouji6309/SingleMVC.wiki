
## 說明
使程式僅載入而不自動執行。若定義後要開始執行，需手動建立 [SingleMVC](SingleMVC) 實例。

可以被定義成任意值，即使是 ```false``` 也可以。

<br>

## 應用
通常只有在覺得執行速度不夠快時才需要這樣做
```php
define('PAUSE', true);
require('SingleMVC.php');

// M、V、C的程式碼...

// 手動建立實例
new SingleMVC();
```

<br>

## 注意
自行定義 PAUSE 一定要在 ```require('SingleMVC.php');``` 之前，不然框架就會自動執行。
