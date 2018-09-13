## 說明
對指定網址做請求，可用來下載或上傳資料。

<br>

## 原型
```php
protected static mixed request(
    string $url, string
    $method = 'get',
    mixed $data = [],
    array $option = [],
    bool $get_header = false
);
```

#### 參數
* ###### url
  請求路徑  
  此數值將會設定 ```CURLOPT_URL```   

* ###### method
  請求方法，一般使用 GET、POST、PUT、DELETE、OPTIONS   
  此數值將會設定 ```CURLOPT_CUSTOMREQUEST```  

* ###### data
  輸入資料，會根據 method 與 option['Header']['Content-Type'] 不同而有所處理  

* ###### option
  設定選項，可用以下索引名稱  
  ```Header```：指定傳送的頭欄位，會套用 ```curl_setopt($ch, CURLOPT_HTTPHEADER, $key.': '.$val)```
  ```Option```：curl 設定，會套用 ```curl_setopt($ch, $key, $val)```  
  
  以下是為方便使用，額外提出可設定的欄位  
  ```Cookie```：指定要送出的 Cookie 內容  
  ```Cookie-File```：若有定義 [COOKIE_DIR](COOKIE_DIR)，則會在下面建立以此為名的 Cookie 檔案  
  ```SSL-Verify```：是否要驗證 SSL 憑證  
  ```Proxy```：指定 Proxy 伺服器，如 ```127.0.0.1:8888```  
  ```HTTP-Version```：指定 HTTP 版本  

* ###### get_header
  是否傳回 HTTP 頭欄位，是則傳回陣列型別
  
#### 回應
* 字串：請求結果的內容
* 陣列：請求結果的頭欄位與內容，索引分別為 ```header``` 和 ```content```

<br>

## 應用
取得指定網址的資料
```php

```
<br>

傳送資料到指定路徑
```php

```
<br>

傳送資料到指定路徑(JSON)
```php

```
<br>

取得指定網址的頭欄位與資料
```php

```
<br>