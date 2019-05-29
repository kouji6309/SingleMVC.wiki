
## 說明
虛擬根目錄，相對於網站根目錄。定義成 [執行腳本(SCRIPT_NAME)](https://secure.php.net/manual/en/reserved.variables.server.php) 所在的虛擬目錄。

<br>

## 應用
主要是讓網址可以指向正確的位置，一般在 View 中使用，有時可搭配 [LANG](LANG(常數)) 來指定語系
```php
<link rel="stylesheet" type="text/css" href="<?=VROOT;?>/assets/css/theme-<?=LANG;?>.css">
```
