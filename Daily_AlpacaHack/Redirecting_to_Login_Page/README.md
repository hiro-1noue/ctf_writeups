# Redirecting to Login Page Writeup

## Problem

### Description

> ユーザーIDは `alpaca`、パスワードは `pacapaca` です。

### Hint

> - ログインしてもフラグを取得することはできません。
> - `index.php` を読むと、`login.php` へリダイレクトするヘッダーを出力した後、フラグを出力していることがわかります。この部分は実行されないのでしょうか？
> - 通常のブラウザからのアクセスでは `login.php` に飛んでしまいますが、`index.php` の内容を確認する方法はいくつかあります。

---

# Overview

最初はログインフォームが表示されていたため、`XSS` や `SQL Injection` 系の問題かと思いましたが、実際はリダイレクトの挙動を利用する問題でした。

ダウンロードしたソースコードの `index.php` を確認すると、`Location` ヘッダーを送信した後にフラグを出力していることが分かります。

```php
<?php
header("Location: login.php");

echo "Flag: " . getenv('FLAG') . "\n";
```

`header()` はレスポンスヘッダーを設定するだけであり、スクリプトの実行を停止するわけではありません。

そのため、通常のブラウザでは自動的に `login.php` へリダイレクトされますが、リダイレクトを追跡しないクライアントでアクセスすれば、レスポンス本文に含まれるフラグを確認できます。

---

# Solution

リダイレクト前のレスポンスを確認する方法はいくつかあります。

- `curl`
- `netcat`
- `Wireshark` でパケットを確認する

今回は最もシンプルな `curl` を使用しました。

`curl` は `-L` オプションを指定しない限りリダイレクトを追跡しないため、そのままレスポンス本文を表示できます。

```bash
curl http://34.170.146.252:12209/index.php
```

実行結果

```text
┌──(hiro㉿kali)-[~/downloads/redirecting-to-login-page/web]
└─$ curl http://34.170.146.252:12209/index.php
Flag: Alpaca{redir3ct_to_y0ur_he4r7}
```

---

# Flag

```text
Alpaca{redir3ct_to_y0ur_he4r7}
```

---

# Note

今回の手法が成立するのは、`Location` ヘッダーを送信した後も PHP の実行が継続しているためです。

もし以下のように `exit();` や `die();` が記述されていた場合は、`echo` が実行されないため、この方法ではフラグを取得できません。

```php
<?php
header("Location: login.php");
exit();

echo "Flag: " . getenv('FLAG');
```
