
## 說明
檢查變數是否為指定型別。

<br>

## 原型
```php
public static instanceof(string $val, array $types): bool
```

#### 參數
* ###### val
  欲檢查的變數。

* ###### types
  型別或型別列表。

#### 回應
是否為指定的型別。

<br>

## 應用
檢查單一型別
```php
$str = 'SingleMVC';
SingleMVC::instanceof($str, 'string');
```
<br>


檢查多種型別
```php
$img = imagecreate(64, 64);
SingleMVC::instanceof($img, ['GdImage', 'gd']);
```