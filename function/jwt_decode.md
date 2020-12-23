
## 說明
[JSON Web Token](https://jwt.io/) 解碼。

<br>

## 原型
```php
jwt_decode(mixed $data, string $secret) : string
```

#### 參數
* ###### data
  標碼內容。

* ###### secret
  密鑰。

#### 回應
解碼結果，若失敗傳回 ```false```

<br>

## 應用
解碼一個 JWT
```php
$jwt = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjoicm9vdCJ9.3aIGKtiAq8x8rYwqzgPZB13MaiYG4Xks--FiABQc5ug';
$data = jwt_decode($jwt, 'password');
```
