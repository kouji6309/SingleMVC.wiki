
## 說明
語系名稱，呼叫 [lang_load](lang_load) 或在網址([路由](控制器與路由))中指定後被定義。

<br>

## 應用
主要用在畫面上，通常搭配 [VROOT](VROOT) 來指定特定語系的資源
```php
<img src="<?=VROOT;?>/assets/images/title-<?=LANG;?>.png" />
```

<br>

## 注意
必須在 [SOURCE_DIR](SOURCE_DIR)/lang 中存在該語系的 PHP 檔才能被載入與定義。
