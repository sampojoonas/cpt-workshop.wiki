## functions.phpとは

functions.phpはテーマフォルダーの直下に置かれる、テーマ機能を定義するファイルだ。

テーマ機能とは：
>テーマ機能とは、テーマを機能に対応させるためテーマ作者によって定義されます。テーマ対応の関数を動作させるには、テーマ内のfunctions.php ファイルで呼び出す必要があります。
>
>[テーマ機能 - WordPress Codex 日本語版](https://wpdocs.osdn.jp/%E3%83%86%E3%83%BC%E3%83%9E%E6%A9%9F%E8%83%BD)  
>[Theme Features - WordPress Codex 英語版](https://codex.wordpress.org/Theme_Features)

functions.phpは主に下記の役割を果たす。

1. CSSとJavaScriptの登録(導入)
2. メニューの登録
3. カスタム投稿タイプの登録

次にこの３つの役割を説明しよう。

### 役割その１：CSSとJavaScriptの登録(導入)

一般的なサイトのコーディングと違ってWordPressでは、CSSとJavaScriptファイルを直接に`head`に書かない。その代わりに、cssとjsファイルはfunctions.phpの中で登録するのは正しい。

```php
function ringo_scripts() {

    // CSSファイルの場合はwp_enqueue_style
    wp_enqueue_style('main-style', get_stylesheet_directory_uri() . '/css/main-style.css', array(), filemtime(get_template_directory() . '/css/main-style.css'), false);

    // JavaScriptファイルの場合はwp_enqueue_script
    wp_enqueue_script( 'jquery' ); // jQueryはデフォルトでWordPressに入っているので、これで十分
    wp_enqueue_script( 'main-script', get_template_directory_uri() . '/js/main.js', array(), filemtime(get_template_directory() . '/js/main.js'), true );
}
add_action('admin_enqueue_scripts', 'ringo_admin_scripts');
```

JavaScriptと違ってPHPファイルは実行する前に完全に読み込まれるので、`add_action`は`function`の前に置くか後に置くかは関係がない。


### 役割その２：メニューの登録

メニューの管理が管理画面でできるため、CSSとJavaScriptファイルと同様に、。

1. **functions.php**の中でメニューの種類を登録。例えば、フッターメニュー
2. **テンプレートファイル**の中で、書くメニューの場所を指定する
3. **管理画面**で、メニューに表示されるリンクを操作する


### 役割その３：カスタム投稿タイプの登録

カスタム投稿タイプに関しては、[カスタム投稿タイプとは](カスタム投稿タイプとは)を参考にしてください。


## functions.phpのあれこれ

### 分割して読みやすくしよう

`functions.php`はどんどん長くなりがちなので、なるべく分割するのがおすすめです。
テーマフォルダーの`functions`フォルダーを作成して、

**テーマフォルダー構造**
```
テーマフォルダー/functions/register_scripts.php
テーマフォルダー/functions/admin_panel.php
テーマフォルダー/functions/cpt_movies.php
テーマフォルダー/functions/tax_movies.php
テーマフォルダー/functions.php
```

**functions.php**
```php
include('functions/register_scripts.php'); // CSSとJSのスクリプト登録
include('functions/admin_panel.php'); // 管理画面のカスタマイズ
include('functions/cpt_movies.php'); // moviesカスタム投稿タイプ
include('functions/tax_movies.php'); // moviesカスタムタクソノミー。タクソノミーとは、カテゴリーやタグのこと
```

様々なテーマ機能をそれぞれのファイルに分割すると、問題が起きた場合に原因になっているファイルを特定するのは簡単になる。

-----

