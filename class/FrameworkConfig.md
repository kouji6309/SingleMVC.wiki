
## 說明
SingleMVC 的設定。可以自行在內部繼續新增其他屬性。

<br>

## 原型
```php
class FrameworkConfig { 
    /* 屬性 */
    public $session : array
    public $routes : array
    public $db : array
    public $lang : string
    public $auto_update : bool
}
```

#### 屬性
* ###### $session
  會話設定。將會當作 [session_start](http://php.net/manual/en/function.session-start.php) 的參數使用。  

<br>

* ###### $routes
  路由設定。指定要將哪個路徑改成另一個路徑，可用正規表示式。  
  系統將識別索引 ```default``` 和 ```404``` 為 預設 與 找不到網頁 的路由。

<br>

* ###### $db
  資料庫設定。相同 [PDO 建構式](https://www.php.net/manual/en/pdo.construct.php) 的參數。
  * dsn：資料來源名稱
  * username：帳號
  * password：密碼
  * options：PDO 連線參數，

<br>

* ###### $lang
  預設語系名稱。需要與 [SOURCE_DIR](SOURCE_DIR)/lang 目錄中檔名一致。

<br>

* ###### $auto_update
  指定是否要自動更新框架。開啟後會於每次執行呼叫 [check_for_updates](check_for_updates) 檢查並更新。效能問題參考[這裡](check_for_updates#注意)

<br>

## 應用
設定會話，詳細選項請參考 [session_start](http://php.net/manual/en/function.session-start.php)
```php
SingleMVC::$config->session = [
    'read_and_close' => true,
];
```
<br>

設定路由，詳細路由設定請參考 [這裡](控制器與路由#路由)
```php
SingleMVC::$config->routes = [
    'default' => 'welcome/index',
    '404' => 'welcome/error_404',
    '(.+)' => 'welcome/index/$1',
];
```
<br>

設定資料庫
```php
SingleMVC::$config->db = [
    'dsn' => 'mysql:host=localhost;dbname=default_db;charset=utf8mb4',
    'username' => 'root',
    'password' => '********',
    'options' => [
        PDO::MYSQL_ATTR_INIT_COMMAND => 'SET NAMES utf8mb4',
        PDO::ATTR_EMULATE_PREPARES => false,
    ],
];
```
<br>

設定預設語系
```php
SingleMVC::$config->lang = 'ja-JP';
```
<br>

設定其他項目
```php
SingleMVC::$config->is_dev = true;
```
<br>

## 注意
路由設定將依序讀取，與到符合的條件便套用並停止續繼往下比對，詳細路由設定請參考[這裡](控制器與路由#路由)。
