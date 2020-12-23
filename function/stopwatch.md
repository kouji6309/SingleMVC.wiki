
## 說明
紀錄執行時間。資料將存於 [$_TIME](%24_TIME) 中。可以用 [stopwatch_format](stopwatch_format) 格式化輸出。

<br>

## 原型
```php
stopwatch(string $tag = '') : void
```

#### 參數
* ###### tag
  註記。重複使用同一註記將會累計每兩次註記間的執行時間與次數。

#### 回應
無

<br>

## 應用
紀錄執行時間
```php
stopwatch('開始');
// ...
sleep(1);
// ...
stopwatch('結束');
```
<br>

記錄區塊的執行時間
```php
for ($i = 0; $i < 10; $i++) {
    stopwatch('FOR迴圈');
    // ...
    sleep(1);
    // ...
    stopwatch('FOR迴圈');
}
```
