
## 說明
傾印資料。[var_dump](https://secure.php.net/manual/en/function.var-dump.php) 的別名，使用方式相同。

<br>

## 原型
```php
dump(mixed $data [, mixed $...]) : void
```

#### 參數
* ###### data
  要傾印的資料。

#### 回應
無

<br>

## 應用
傾印陣列
```php
$data = [1, 2 ["a", "b"]];
dump($data);
```
<br>

傾印多筆資料
```php
$a = 3.1;
$b = true;
dump($a, $b);
```
