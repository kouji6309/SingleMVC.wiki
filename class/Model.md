## 說明
模型的基底類別。

<br>

## 原型
```php
abstract class Model extends AutoLoader {
    /* 屬性 */
    protected static PDO $db_pdo;
    protected PDOStatement $db_statement;
    
    /* 方法 */
    protected static string password_hash(string $password);
    protected static bool password_verify(string $password, string $hash);

    protected static mixed request(
        string $url,
        string $method = 'get',
        mixed $data = [],
        array $option = [],
        bool $get_header = false
    );
    protected static resource request_async(
        string $url,
        string $method = 'get',
        mixed $data = [],
        array $option = []
    );
    protected static array request_run(
        array $rs = [],
        int $start = 0,
        int $length = -1,
        bool $get_header = false
    );

    protected bool db_connect();
    protected PDOStatement db_query(string $statement);
    protected PDOStatement db_prepare(string $statement);
    protected string db_insert();
    protected array db_select(bool $force_array = false);
    protected int db_update();
    protected bool db_bind(mixed $parameter, mixed $value = '', int $type = PDO::PARAM_STR);
    protected bool db_begin();
    protected bool db_commit();
    protected bool db_rollBack();
    protected string db_debug();
}
```
<br>

#### 屬性
* ###### $db_pdo
  。

* ###### $db_statement
  。


#### 方法
* ###### password_hash
  。

* ###### password_verify
  。

* ###### request
  。

* ###### request_async
  。

* ###### request_run
  。

* ###### db_connect
  。

* ###### db_query
  。

* ###### db_prepare
  。

* ###### db_insert
  。

* ###### db_select
  。

* ###### db_update
  。

* ###### db_bind
  。

* ###### db_begin
  。

* ###### db_commit
  。

* ###### db_rollBack
  。

* ###### db_debug
  。


<br>

## 應用
。
```php

```
