
## 說明
設定 ```HTTP/1.1 404``` 的狀態碼。

<br>

## 原型
```php
header_404() : void
```

#### 參數
無。

#### 回應
無。

<br>

## 應用
在任意處直接呼叫
```php
public function no_found() {
    header_404();
}
```
