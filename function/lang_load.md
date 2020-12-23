
## 說明
載入指定的語系。載入成功後即不再載入其他語系。[SingleMVC::lang_load](SingleMVC#lang_load) 的別名。

<br>

## 原型
```php
lang_load(string $key = '', string &$now = '') : bool
```

#### 參數
* ###### lang
  語系名稱。需要與 [SOURCE_DIR](SOURCE_DIR)/lang 目錄中檔名一致。

* ###### now
  目前設定的語系名稱。

#### 回應
是否成功載入

<br>

## 應用
載入 繁體中文(台灣) 的語系
```php
lang_load('zh-TW');
```
