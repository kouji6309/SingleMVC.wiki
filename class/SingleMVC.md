
## 說明
框架主體，幾乎所有事情都種裡開始。

<br>

## 原型
```php
class SingleMVC { 
    /* 屬性 */
    public static $config : FrameworkConfig
    public static $lang : array
    public static $view : array
    
    /* 方法 */
    public __construct(array $args = [])
    public static require(string $file) : mixed
    public static require_check(string $file) : mixed
    public static is_instanceof(string $val, array $types): bool
    public static input([string $key = null, string $type = null]) : mixed
    public static output(string $view, mixed $data = [], bool $cr = false) : mixed

    public static session(string $key, mixed $value = null) : mixed;
    public static cookie(
        string $key,
        mixed $value = null,
        mixed $expires = 0,
        string $path = '',
        string $domain = '',
        bool $secure = false,
        bool $httponly = false
    ) : mixed

    public static lang(string $key = '') : mixed
    public static lang_load(string $lang = '', string &$now = null) : bool
    public static composer_update(bool $details = false) : mixed
    public static check_for_updates(bool $details = false) : mixed
    public static autoload_register() : void
}
```
<br>

#### 屬性
* ###### [$config](FrameworkConfig)
  程式組態設定。

* ###### $lang
  載入的語系資料。

* ###### $view
  單頁用的 View 內容。

#### 方法
* ###### [__construct](SingleMVC.__construct)
  建構函數。在建立時同時會執行 SingleMVC 框架的內容。

* ###### [require](SingleMVC.require)
  載入檔案。載入前會執行 require_check 做檢查。

* ###### [require_check](SingleMVC.require_check)
  檢查檔案是否可以載入。
  
* ###### [is_instanceof](SingleMVC.is_instanceof)
  檢查變數是否為指定型別。

* ###### [input](input)
  取得輸入的資料。
  
* ###### [output](output)
  輸出 View。

* ###### [session](session)
  取得或設定 Session。

* ###### [cookie](cookie)
  取得或設定 Cookie。

* ###### [lang](lang)
  取得語系內容。

* ###### [lang_load](lang_load)
  讀取語系。

* ###### [composer_update](SingleMVC.composer_update)
  下載或更新 Composer 套件。

* ###### [check_for_updates](check_for_updates)
  檢查框架更新。

* ###### [autoload_register](SingleMVC.autoload_register)
  註冊自動載入函數。


<br>

## 應用
1.當定義常數 [PAUSE](PAUSE) 後，需自行建立 SingleMVC 實例。
```php
define('PAUSE', true);
require('SingleMVC.php');

// M、V、C的程式碼...

// 手動建立實例
new SingleMVC();
```
<br>

2.在使用 [PHPUnit](https://phpunit.de/) 時需要測試完整流程，參數見 [__construct](SingleMVC.__construct) 建構式。
```php
<?php
class CoreTest extends PHPUnit\Framework\TestCase {
    public function test_index() {
        new SingleMVC([
            'REQUEST_URI' => '/welcome/index?ref=logo',
        ]);

        // 做點測試
    }
}
```
