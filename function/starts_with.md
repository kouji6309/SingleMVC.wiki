
## 說明
檢查字串是否以特定字串開頭。

<br>

## 原型
```php
bool starts_with(string $haystack, string $needle);
```

#### 參數
* ###### haystack
  被搜尋的字串 。

* ###### needle
  尋找目標。若不是字串，將會被轉成字串。

#### 回應
是否以特定字串開頭。

<br>

## 應用
檢查字串
```php
if (starts_with('abcdefg', 'abc')) {
    output('text', '找到了');
} else {
    output('text', '找不到...');
}
```
