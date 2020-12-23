
## 說明
輸出資料至緩衝區。[SingleMVC::output](SingleMVC#output) 的別名。  
此函數通常用來做最後的輸出，若是要在 View 中印出變數，請使用原生 [echo](http://php.net/manual/en/function.echo.php) 函數

<br>

## 原型
```php
output(string $view, mixed $data = [], mixed $flag = false) : mixed
```

#### 參數
* ###### view
  輸出種類。輸出前將設定對應的 ```Content-Type```，若非有效值 ，會指定為 ```octet-stream```，若再包含 ```.``` 則會視為下載檔案。  
  有效值：```json```、```html```、```text```、```jpeg```、```png``` 和 View 名稱。

* ###### data
  輸出的資料。若為陣列或物件且 ```view``` 為 View 名稱將會展開成員。

* ###### flag
  附加選項。
  * 布林：是否傳回並清除輸出的內容
  * 整數：指定 HTTP 回應碼

#### 回應
* 字串：輸出至緩衝區的內容。
* ```null```：不傳回。

<br>

## 應用
輸出指定的 View
```php
output('header', ['title' => 'Hello World']);
output('body');
output('footer');
```
<br>

輸出純文字
```php
output('text', 'OK');
```
<br>

輸出 HTML
```php
output('html', '<div class="red">OK</div>');
```
<br>

輸出 JSON ([REST](REST) 錯誤訊息)
```php
output('json', ['message' => 'not found'], 404);
```

<br>

輸出圖片
```php
output('png', imagecreatefrompng(ROOT.DS.'images'.DS.'logo.png'));
```

<br>

取得 JSON
```php
$json = output('json', ['key' => 'value'], true);
```

<br>

下載檔案
```php
output('foo.zip', file_get_contents(ROOT.DS.'files'.DS.'foo.zip'));
```
