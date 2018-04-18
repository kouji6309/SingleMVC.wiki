## 說明
輸出資料至緩衝區。

<br>

## 原型
```php
string output(string $view, mixed $data = [], bool $cr = false);
```

#### 參數
* ###### view
  輸出種類。輸出前將設定對應的 Content-Type，若非有效值 ，會指定為 octet-stream。  
  有效值：json、html、text、View 名稱。

* ###### data
  輸出的資料。若為陣列或物件且 view 為 View 名稱將會展開成員。

* ###### cr
  是否回傳輸出結果。

#### 回應
* 字串：輸出至緩衝區的內容。
* null：不傳回。

<br>

## 應用
輸出指定的 View
```php
public function index() {
    output('header', ['title' => 'Hello World']);
    output('body');
    output('footer');
}
```
<br>

輸出純文字
```php
public function index() {
    output('text', 'OK');
}
```
<br>

輸出 JSON
```php
public function index() {
    output('json', ['key' => 'value']);
}
```
<br>

輸出 HTML
```php
public function index() {
    output('html', '<div class="red">OK</div>');
}
```