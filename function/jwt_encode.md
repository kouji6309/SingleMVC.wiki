
## 說明
[JSON Web Token](https://jwt.io/) 編碼。

<br>

## 原型
```php
jwt_encode(mixed $data, string $secret) : string
```

#### 參數
* ###### data
  標碼內容。

* ###### secret
  密鑰。

#### 回應
編碼結果

<br>

## 應用
建立一個 JWT
```php
$jwt = jwt_encode(['user' => 'root'], 'password');
```
