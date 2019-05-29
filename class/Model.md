
## 說明
模型的基底類別。

<br>

## 原型
```php
abstract class Model {
    /* 屬性 */
    protected static PDO $db_pdo;
    protected PDOStatement $db_statement;
    
    /* 方法 */
    protected bool db_connect();
    protected string db_debug();
    protected bool db_begin();
    protected bool db_commit();
    protected bool db_rollBack();
    protected PDOStatement db_query(string $statement);
    protected PDOStatement db_prepare(string $statement);
    protected mixed db_insert();
    protected array db_select(bool $force_array = false);
    protected int db_update();
    protected bool db_bind(
        mixed $parameter,
        mixed $value = '',
        int $type = PDO::PARAM_STR
    );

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
    protected static mixed request_run(
        mixed $rs,
        int $start = 0,
        int $length = -1,
        bool $get_header = false
    );
    protected static array request_parse(string $response);
}
```
<br>

#### 屬性
* ###### [$db_pdo](Model.db_pdo)
  PDO 物件。框架中所有繼承 Model 的物件將共用連線。

* ###### [$db_statement](Model.db_statement)
  最後的 PDO 敘述。每個繼承 Model 的物件各自擁有。


#### 方法
* ###### [db_connect](Model.db_connect)
  連線 SQL 資料庫。傳回是否已連線。

* ###### [db_begin](Model.db_begin)
  開始交易。

* ###### [db_commit](Model.db_commit)
  提交交易。

* ###### [db_rollBack](Model.db_rollBack)
  復原交易。

* ###### [db_debug](Model.db_debug)
  取得除錯資訊。

* ###### [db_query](Model.db_query)
  執行 SQL 指令。傳回 PDO 敘述。

* ###### [db_prepare](Model.db_prepare)
  準備 SQL 指令。傳回 PDO 敘述。

* ###### [db_bind](Model.db_bind)
  綁定數值。

* ###### [db_insert](Model.db_insert)
  插入資料。傳回新增的編號。

* ###### [db_select](Model.db_select)
  取得資料。

* ###### [db_update](Model.db_update)
  更新資料。傳回更新列數。

　
* ###### [password_hash](Model.password_hash)
  建立密碼的雜湊值。原生函數 [password_hash](https://secure.php.net/manual/en/function.password-hash.php) 的別名。

* ###### [password_verify](Model.password_verify)
  驗證密碼與雜湊值。原生函數 [password_verify](https://secure.php.net/manual/en/function.password-verify.php) 的別名。

　
* ###### [request](Model.request)
  建立並執行一個請求。

* ###### [request_async](Model.request_async)
  建立一個非同步請求。

* ###### [request_run](Model.request_run)
  執行多個非同步請求。

* ###### [request_parse](Model.request_parse)
  解析請求的回應。

<br>

## 應用
建立模型，並使用 SingleMVC 提供的功能
```php
class News extends Model {
    public function getNews($id) {
        $r = self::request('https://www.example.com/api/news', 'get', ['id' => $id]);
        $r = json_decode($r, true);
        return $r['data'] ?? 'error';
    }
}
```
