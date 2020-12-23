
## 說明
下載或更新 [Composer](https://getcomposer.org/) 套件。  

<br>

## 原型
```php
public static composer_update(bool $details = false) : mixed
```

#### 參數
* ###### details
  指定是否傳回細節。

#### 回應
* 布林：表示下載/更新成功或是失敗。
* 陣列：包含結果、訊息與紀錄。

<br>

## 應用
更新 [Composer](https://getcomposer.org/) 套件
```php
$result = SingleMVC::composer_update(true);
if ($result['status'] !== 0) {
    exit($result['message']);
}
```
<br>

## 注意
本功能需要網站 [ROOT](ROOT) 目錄需可寫入、較多記憶體、執行時間較久，若無法成功更新，請自行上傳 ```vendor``` 資料夾。
