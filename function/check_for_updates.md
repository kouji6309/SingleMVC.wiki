
## 說明
檢查 SingleMVC 更新，使用 [VERSION](VERSION) 比對[線上](https://github.com/kouji6309/SingleMVC/blob/master/SingleMVC.php)版本。[SingleMVC::check_for_updates](SingleMVC#check_for_updates) 的別名。

<br>

## 原型
```php
mixed check_for_updates(bool $details = false);
```

#### 參數
* ###### details
  指定是否傳回細節。

#### 回應
* 布林：表示是否有新版。
* 陣列：包含結果、線上版本、目前版本與原始碼。

<br>

## 應用
檢查版本
```php
if (check_for_updates()) {
    output('text', '有新版框架');
}
```
<br>

檢查版本並顯示細節
```php
$data = check_for_updates(true);
if ($data['result'] == 0) {
    output('text', '版本相同');
} else if ($data['result'] == -1) {
    output('text', '版本較舊');
} else if ($data['result'] == 1) {
    output('text', '版本較新');
}
output('text', ' 線上版本 '.$data['online'].'，目前版本 '.$data['current']);
```
<br>

更新框架，搭配 [\_\_FRAMEWORK__](__FRAMEWORK__) 以更新框架檔案
```php
public function update() {
    if (($r = check_for_updates(true)) && $r['result'] < 0) {
        if (file_put_contents(__FRAMEWORK__, $r['file'])) {
            output('text', 'Framework has been updated.');
        } else {
            output('text', 'Unable to update framework.');
        }
    } else {
        output('text', 'Framework is up-to-date.');
    }
}
```
