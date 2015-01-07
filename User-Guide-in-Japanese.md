## どこどこJP PHPオブジェクトライブラリ
本 PHP ライブラリを使用する事で簡単に判定値にアクセスする事が可能となります。 このライブラリはPHP5を対象としたオブジェクトファイルです。

### ライセンス
このライブラリは[GNU Lesser General Public License（LGPL）](http://www.gnu.org/copyleft/lesser.html "GNU Lesser General Public License")のもとで公開します。

### 履歴
変更履歴を記載しています。

|version|日付|詳細|
|---|----|---|
|1.0.0|2010/08/25|公開|
|1.0.1|2010/09/02|修正|
|1.0.2|2011/08/24|修正|
|1.0.4|2015/01/07|修正|

### 実装例
```c
<?php
require_once( "docodoco.class.php" );
 
$obj = new DocodocoJP( "APIキー1", "APIキー2" );    // $objは任意の変数名
$obj->SetIp( "210.251.250.30" );
$obj->GetAttribute();
 
echo $obj->PrefJName;
?>
```

### コンストラクタ

* `DocodocoJP( [string $key1, string $key2, boolean $exe] )`　どこどこJP ライブラリのコンストラクタ
`$key1`：APIキー1
`$key2`：APIキー2
`$exe`：自動実行（true/default:false）


### プロパティ

|プロパティ|型|説明|
|---|----|---|
|Config|protected array|どこどこJPに接続に必要な設定|
|Status|protected array|接続ステータス|
|各種判定値名|public string|プロパティはRESTのリターンパラメータに準じる|

### 関数

|関数|戻り値|説明|
|----|----|----|
|`SetKey1( string $key1 )`|boolean 成否|どこどこ APIキー1をセット|
|`SetKey2( string $key2 )`|boolean 成否|どこどこ APIキー2をセット|
|`SetKey( array $apikey )`|boolean 成否|どこどこ APIキー1、APIキー2をセット<br />`$apikey`<br />`key1`：APIキー1<br />`key2`：APIキー2|
|`SetIp( string $ip )`|boolean 成否|検索対象のIPアドレスのセット|
|`SetChar( string $character )`|boolean 成否|文字コードのセット<br />`$character`<br />JIS<br />Shift_JIS<br />EUC-JP<br />UTF-8|
|`SetConfig( array $config )`|boolean 成否|APIキー、検索IPアドレス、文字コードのセット<br />`$config`<br />`key1`：APIキー1<br />`key2`：APIキー2<br />`ip`：検索IP<br />`char`：文字コード|
|`GetAttribute( [string $return] )`|mixed 成否/結果|どこどこJPの値取得<br />`$return`：array（結果を連想配列で受け取る）|
|`GetArray()`|array 判定結果|判定結果を連想配列で取り出す|
|`GetStatusCode()`|integer コード|ステータスコードの取得|
|`GetStatusMessage()`|string メッセージ|ステータスメッセージの取得|
|`GetStatus()`|array ステータス|ステータスを連想配列で取得|


## 使用例
### IPアドレスの検索
```c
<?php
require_once( "docodoco.class.php" );
 
$obj = new DocodocoJP();
$obj->SetKey( array( "key1" => "APIキー1",
                     "key2" => "APIキー2"
                   ));
$obj->SetIp( "210.251.250.30" );
$obj->GetAttribute();
 
echo $obj->OrgName;
?>
```

### 判定値をShift_JISの配列で受け取る
```c
<?php
mb_internal_encoding('Shift_JIS');
mb_http_output('Shift_JIS');

require_once( "docodoco.class.php" );
 
$obj = new DocodocoJP();
$obj->SetConfig( array( "key1" => "APIキー1",
                        "key2" => "APIキー2"
                       ));
$obj->GetAttribute();
$hoge = $obj->GetArray();
 
echo $hoge["CityJName"]."<br />\n";
?>
```

### 複数のIPアドレスを検索する
```c
<?php
mb_internal_encoding('Shift_JIS');
mb_http_output('Shift_JIS');

require_once( "docodoco.class.php" );
 
$ipaddr = array( "120.137.170.1",
                 "120.137.170.2",
                 "120.137.170.3"
               );
 
$obj = new DocodocoJP( "APIキー1", "APIキー2" );
 
foreach ( $ipaddr as $value ) {
    $obj->SetIp( $value );
    $hoge[] = $obj->GetAttribute( "array" );
}
 
echo $hoge[0]["IP"]."｜".$hoge[0]["PrefJName"]."<br />\n";
echo $hoge[1]["IP"]."｜".$hoge[1]["PrefJName"]."<br />\n";
echo $hoge[2]["IP"]."｜".$hoge[2]["PrefJName"]."<br />\n";
?>
```