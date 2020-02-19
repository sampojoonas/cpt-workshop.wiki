WordPressのループ「The Loop」はカスタムテーマの一番大事な機能です。

The Loopは、ページの種類によって、投稿データをデータベースから引っ張って、ページの中で表示するコード。

The Loopが表示する内容：

* 固定ページ： (例 ringosite.com/access/)　URLに該当する固定ページの情報のみ
* 投稿ページ：　(例 ringosite.com/2020/02/concert-review/)　URLに該当する投稿の情報のみ
* 投稿一覧ページ：　URLに該当する投稿を全て表示する

**方法１：**

```php
<?php 
if ( have_posts() ) { // このページの条件で結果が出たかどうか
  while ( have_posts() ) { // 結果がある限り中のコードを実行する
    the_post(); // 投稿をロードする
    //
    // Post Content here
    //
  }
} else {
  <p><?php esc_html_e( 'お探しの投稿は見つかりませんでした。' ); ?></p>
} // end if
```

**方法２：**

```php
<?php if ( have_posts() ) : while ( have_posts() ) : the_post(); ?>

// 投稿自体

<?php endwhile; else : ?>
  <p><?php esc_html_e( 'Sorry, no posts matched your criteria.' ); ?></p>
<?php endif; ?>
```

## The Loopの条件は？どんなときにどんなデータが出てくる？

**index.php**
index.phpがないとテーマは動かない。

**page.php**
page.phpを作成すると、固定ページにアクセスしたらindex.phpの代わりにpage.phpが読み込まれる

**single.php**
single.phpを作成すると、固定ページにアクセスしたらindex.phpの代わりにpage.phpが読み込まれる

**category.php**


**single-{post_type}.php** 例）single-movie.php
カスタム投稿タイプの