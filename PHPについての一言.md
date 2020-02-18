簡単すぎていうと、PHPファイルは、拡張機能が付いているHTMLファイル。PHP開始タグ`<?php`が入っていないファイルは普通のHTMLファイルとして扱われる。だが、PHPファイルをブラウザーで表示させるために、PHPをサポートしているサーバーが必要だ。MAMPは十分だ。VSCodeなどエディターにPHPサーバーをインストールするのも可能。

## 基本

* 開始タグ`<?php`がないとPHPの機能が使えない
* PHPコードの後にHTMLを書きたかったら、`?>`終了タグが必要
* 変数の前に`$`を入れる。 (JavaScriptのvar, const, letみたいなのを使わない)
* 型は基本的に自動で決まる。(C#, TypeScriptなどと違う)
* 文末に`;`を入れる (Python, Rubyなどと違う)

## 使ってみよう

PHPタグの中に書いてあるコードはブラウザーで表示されない。タグの中からコードを書き出すために`echo`が必要だ。

**index.php**
```php
<?php
  echo "<p>Hello World</p>";
?>
```
ブラウザーが見る結果：
```html
<p>Hello World</p>
```

`<?php`と`?>`の中にPHPコードを書く。それ以外のコードはHTML扱いになる。

`echo`はHTML


## よく使うパターン

### 変数の宣伝

```php
<?php
  $my_number; // コメントはこう書ける
  $my_number = 309438729; // 実は、上の行は入れなくてもいい
  echo $my_number; // echoはHTMLコードとしてものを出力させる
?>
```
結果：`309438729`

### 文字列と変数の連結

文字列と変数を連結する場合は、間に`.`を入れます。

```php
<?php
  $first_name = "太郎";
  $last_name = "田中";
  $full_name = $last_name . " " . $full_name;
  echo $full_name;
?>
```
出力：`田中 太郎`

### ArrayとObjectの中身を確認する

`print_r($object)`で`$object`の中身が出力できる。**コードを本番環境に移行する前にかならず削除しよう！！**