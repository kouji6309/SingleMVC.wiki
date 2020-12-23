
## 說明
取得語系內容。[SingleMVC::lang](SingleMVC#lang-1) 的別名。

<br>

## 原型
```php
lang(mixed $key = '') : mixed
```

#### 參數
* ###### key
  索引名稱。

#### 回應
符合```key``` 的內容。若無符合傳回 ```{MISSING}```

<br>

## 應用
取得 ```title``` 的語系
```php
$title = lang('title');
```
<br>

取得 ```home``` 索引下 ```title``` 的語系
```php
$title = input(['home', 'title']);
```
