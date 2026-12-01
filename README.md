# LAMP環境の構築

Ubuntu上でLAMP環境を構築した際の作業記録です。

## 概要

Ubuntu環境にApache、MySQL、PHPを導入し、Webサーバーとデータベースが連携する環境を構築しました。

また、VirtualHostによる複数Webサイトの公開や、WordPressの導入・動作確認も行いました。

## 制作背景・目的

今後エンジニアとして働くことを見据え、アプリケーションの開発だけでなく、Webサービスを動かすためのサーバーやインフラの仕組みについても理解を深めたいと考えました。

特に、クラウド環境での開発や運用にも関心があり、その基礎となるLinuxの操作やWebサーバー、データベースの構築を実践的に学ぶことを目的として、本課題に取り組みました。

VirtualBox上にUbuntu環境を構築し、Apache・MySQL・PHPを組み合わせたLAMP環境の構築を行いました。また、WordPressの導入や各種設定を通じて、Webサービスが動作するまでの仕組みを一通り経験しました。

## 使用技術・環境

| 項目 | 内容 |
|---|---|
| 仮想化ソフトウェア | VirtualBox |
| OS | Ubuntu 22.04.3 LTS |
| Webサーバー | Apache 2.4 |
| プログラミング言語 | PHP 7.4.33 |
| データベース | MySQL 8.0.46 |
| CMS | WordPress |
| 時刻同期 | Chrony |
| ファイアウォール | UFW |

## 実施内容

### 1. サーバーの基本設定

- タイムゾーンを日本時間（Asia/Tokyo）に設定
- Chronyによる時刻同期
- UFWによるHTTP通信（80番ポート）の許可

### 2. Apacheの構築

- VirtualHostによる2つのWebサイトの公開
  - 名字側のサイト：`yamaguchi-hbtask.local`
    - 表示内容：「こんにちは。ありがとう。」
  - 名前側のサイト：`akito-hbtask.local`
    - 表示内容：「ありがとう。こんにちは。」
- `/etc/hosts`を編集してローカルドメインを設定
- ブラウザから各Webサイトへのアクセスを確認

### 3. PHPの導入

- PHP 7.4のインストール
- Apache上でPHPを実行するための設定
- `phpinfo()`による動作確認
- `phpinfo.php`を名字側のWebサイトのドキュメントルートに配置
- ブラウザから `http://yamaguchi-hbtask.local/phpinfo.php` にアクセスし、PHPの情報が表示されることを確認

### 4. MySQLの構築とPHPとの連携

- MySQL 8.0のインストール
- `hbtask`データベースの作成
- `meibo`テーブルの作成
  - `number`（INT）
  - `username`（VARCHAR）
- 専用ユーザーの作成とアクセス権限の設定
- `number`が1のレコードから`username`を取得するSQLを実行
- PHPからMySQLに接続し、取得した氏名をWebページに表示

### 5. WordPressの導入

- WordPressのダウンロードと配置
- WordPress用データベースの作成
- 初期設定とブログ記事の投稿
- ブラウザから記事が表示されることを確認

### WordPressの動作確認

![WordPress](スクリーンショット%20WordPress.png)

### ドメイン名の変更

Apache・PHP・MySQL・WordPressの構築と動作確認を、初期動作確認用のドメイン名（xxx-hbtask.local、yyy-hbtask.local）で行いました。

その後、課題の指定に合わせて、名字側と名前側のドメイン名に変更しました。

ApacheのVirtualHost設定ファイル、Webサイトのディレクトリ、`/etc/hosts`の記述などを修正し、変更後のドメイン名でも正常にアクセスできることを確認しました。

## 発生した問題と解決

### 1. 日本語の文字化け

VirtualHostで公開したWebページで日本語が文字化けする問題が発生しました。

修正前の状態を確認した後、HTMLファイルの文字コード指定を確認し、`head`要素内に以下の記述を追加しました。

```html
<meta charset="UTF-8">
```

修正後、日本語が正常に表示されることを確認しました。

#### 修正前の表示

![文字化け修正前 xxx](スクリーンショット%20文字化けxxx.png)

![文字化け修正前 yyy](スクリーンショット%20文字化けyyy.png)

#### 修正後の表示

![文字化け修正後 xxx](スクリーンショット%20文字化け修正xxx.png)

![文字化け修正後 yyy](スクリーンショット%20文字化け修正yyy.png)

### 2. ドメイン名の変更

初期動作確認では仮のドメイン名（xxx-hbtask.local、yyy-hbtask.local）を使用しました。
その後、課題で指定された名字・名前のドメイン名に変更しました。

ApacheのVirtualHost設定ファイル、Webサイトのディレクトリ、`/etc/hosts`の記述を修正し、変更後のドメイン名で正常にアクセスできることを確認しました。

#### ドメイン名変更後の表示

![ドメイン名変更 xxx](スクリーンショット%20ドメイン名修正xxx.png)

![ドメイン名変更 yyy](スクリーンショット%20ドメイン名修正yyy.png)

### 3. PHP・データベース連携の表示確認

PHPからデータベースの情報を取得し、Webページに表示できることを確認しました。

#### ドメイン修正前の名前表示のテスト

![ドメイン修正前表示確認テスト](スクリーンショット%20ドメイン修正前名前表示テスト.png)

#### 名前表示のテスト

![表示確認テスト](スクリーンショット%20名前表示テスト.png)

#### データベース修正後の表示

![データベース連携の表示](スクリーンショット%20名前表示.png)

## 主なコマンド操作

実際の構築作業で使用した主なコマンドを、工程ごとに整理しています。

### 1. OSの更新・時刻同期

```bash
sudo apt update
sudo apt install chrony
```

Chronyの設定ファイル `/etc/chrony/chrony.conf` を編集し、指定されたNTPサーバーを設定しました。

```conf
server ntp1.jst.mfeed.ad.jp iburst
server ntp2.jst.mfeed.ad.jp iburst
server ntp3.jst.mfeed.ad.jp iburst
```

設定後、サービスを有効化・起動し、時刻同期の状態を確認しました。

```bash
sudo systemctl enable --now chrony
chronyc sources -v
sudo systemctl restart chrony
timedatectl
```

### 2. ファイアウォールの設定

```bash
sudo ufw status verbose
sudo ufw allow 80/tcp
sudo ufw enable
```

HTTP通信に使用する80番ポートを許可し、UFWを有効化しました。

### 3. Apacheのインストール・起動

```bash
sudo apt install apache2
sudo systemctl enable --now apache2
systemctl status apache2 --no-pager
```

Apacheをインストールし、自動起動を設定しました。

`curl`を使用してローカル環境からWebサーバーにアクセスできることも確認しました。

```bash
sudo apt install curl
curl http://localhost
```

### 4. MySQLのインストール

```bash
sudo apt install mysql-server
systemctl status mysql --no-pager
sudo mysql
```

MySQLをインストールし、サービスの状態を確認した後、MySQLにログインしてデータベースの設定を行いました。

### 5. PHPのインストール

```bash
sudo apt install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt update
sudo apt install php7.4 libapache2-mod-php7.4 php7.4-mysql
php -v
```

PHP 7.4とApache・MySQLとの連携に必要なパッケージをインストールしました。

PHPの動作確認用ファイルを作成しました。

```php
<?php
phpinfo();
?>
```

作成後、Apacheを再起動し、ブラウザからPHPの情報が表示されることを確認しました。

```bash
sudo systemctl restart apache2
```

### 6. VirtualHostの設定

Webサイトごとのドキュメントルートを作成しました。

```bash
sudo mkdir -p /var/www/xxx-hbtask
sudo mkdir -p /var/www/yyy-hbtask
```

それぞれのディレクトリにHTMLファイルを配置し、ApacheのVirtualHost設定ファイルを作成しました。

設定ファイルの配置先：

- `/etc/apache2/sites-available/xxx-hbtask.conf`
- `/etc/apache2/sites-available/yyy-hbtask.conf`

設定後、サイトを有効化し、設定ファイルの構文を確認してApacheに反映しました。

```bash
sudo a2ensite xxx-hbtask.conf yyy-hbtask.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

### 7. hostsファイルの設定

`/etc/hosts`にローカルドメインとIPアドレスの対応を追加しました。

```text
127.0.0.1 xxx-hbtask.local
127.0.0.1 yyy-hbtask.local
```

これにより、設定したドメイン名で各Webサイトにアクセスできるようにしました。

### 8. PHPとMySQLの連携

PHPからMySQLに接続し、`meibo`テーブルからデータを取得するプログラムを作成しました。

```php
<?php
$conn = new mysqli("localhost", "hbuser", "YOUR_PASSWORD", "hbtask");

if ($conn->connect_error) {
    die("DB connection failed: " . $conn->connect_error);
}

$result = $conn->query("SELECT username FROM meibo WHERE number = 1");
$row = $result->fetch_assoc();

echo "私の名前は " . htmlspecialchars($row["username"], ENT_QUOTES, "UTF-8") . " です。";

$conn->close();
?>
```

※パスワードは公開しないよう、サンプルでは伏せています。

### 9. WordPressの導入

WordPress公式サイトからファイルをダウンロードし、展開しました。

```bash
wget https://wordpress.org/latest.tar.gz -O /tmp/wordpress.tar.gz
tar -xzf /tmp/wordpress.tar.gz -C /tmp
```

WordPressをWebサイトのディレクトリに配置し、Apacheからアクセスできるよう所有者を変更しました。

```bash
sudo mkdir -p /var/www/xxx-hbtask/blog
sudo cp -a /tmp/wordpress/. /var/www/xxx-hbtask/blog/
sudo chown -R www-data:www-data /var/www/xxx-hbtask/blog
```

WordPressの動作に必要なPHP拡張機能をインストールし、ApacheのRewriteモジュールを有効化しました。

```bash
sudo apt install php7.4-curl php7.4-gd php7.4-mbstring php7.4-xml php7.4-zip
sudo a2enmod rewrite
sudo systemctl restart apache2
```

### 10. ドメイン名およびMySQL設定の変更

初期構築では、仮のドメイン名として `xxx-hbtask.local` と `yyy-hbtask.local` を使用していました。

データベースに登録されている氏名を更新しました。

- `xxx-hbtask.local` → `yamaguchi-hbtask.local`
- `yyy-hbtask.local` → `akito-hbtask.local`

#### 10-1. 設定ファイルのバックアップ

変更前の設定を復元できるように、hostsファイルとApacheのVirtualHost設定ファイルをバックアップしました。

```bash
sudo cp /etc/hosts /etc/hosts.bak
sudo cp /etc/apache2/sites-available/xxx-hbtask.conf /etc/apache2/sites-available/xxx-hbtask.conf.bak
sudo cp /etc/apache2/sites-available/yyy-hbtask.conf /etc/apache2/sites-available/yyy-hbtask.conf.bak
```

#### 10-2. 既存サイトの無効化と名称変更

設定を変更するため、既存のVirtualHostを無効化しました。

```bash
sudo a2dissite xxx-hbtask.conf yyy-hbtask.conf
```

続いて、WebサイトのディレクトリとApacheの設定ファイルを、最終的なドメイン名に合わせて変更しました。

```bash
sudo mv /var/www/xxx-hbtask /var/www/yamaguchi-hbtask
sudo mv /var/www/yyy-hbtask /var/www/akito-hbtask

sudo mv /etc/apache2/sites-available/xxx-hbtask.conf /etc/apache2/sites-available/yamaguchi-hbtask.conf
sudo mv /etc/apache2/sites-available/yyy-hbtask.conf /etc/apache2/sites-available/akito-hbtask.conf
```

#### 10-3. hostsファイルの変更

旧ドメインの登録を削除し、新しいドメイン名を登録しました。

```bash
sudo sed -i '/xxx-hbtask.local/d; /yyy-hbtask.local/d' /etc/hosts

echo "127.0.0.1 yamaguchi-hbtask.local" | sudo tee -a /etc/hosts
echo "127.0.0.1 akito-hbtask.local" | sudo tee -a /etc/hosts
```

#### 10-4. Apache設定の有効化と反映

変更後のVirtualHost設定を有効化し、設定ファイルの構文を確認してからApacheに反映しました。

```bash
sudo a2ensite yamaguchi-hbtask.conf akito-hbtask.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

#### 10-5. MySQLの登録情報変更

ドメイン名の変更に合わせて、MySQLのデータベース `hbtask` にあるテーブル `meibo` の登録情報を更新しました。

`number` が `1` のレコードについて、氏名を変更しました。

```sql
UPDATE hbtask.meibo
SET username = 'yamaguchiakito'
WHERE number = 1;

SELECT * FROM hbtask.meibo;
```

`SELECT` 文を実行し、更新した内容が反映されていることを確認しました。

#### 10-6. WordPressのURL設定変更

WordPressの設置先ドメインを変更したため、データベース `wordpress` の `wp_options` テーブルにある `siteurl` と `home` を更新しました。

```bash
sudo mysql wordpress -e "UPDATE wp_options SET option_value = 'http\://yamaguchi-hbtask.local/blog' WHERE option_name IN ('siteurl', 'home');"
```

続いて、設定が正しく変更されたことを確認しました。

```bash
sudo mysql wordpress -e "SELECT option_name, option_value FROM wp_options WHERE option_name IN ('siteurl', 'home');"
```

## 学んだこと・工夫したこと

- VirtualHostを利用することで、1つのApacheサーバー上で複数のWebサイトを公開できることを学びました。
- PHPとMySQLを連携させ、データベースの情報をWebページに表示する仕組みを確認しました。
- 構築中に発生した文字化けについて、HTMLの記述を確認して原因を調べ、修正しました。
- Web環境の構築では、各ソフトウェアの導入だけでなく、それぞれの設定を適切に組み合わせることが重要だと学びました。

## 参考資料

- [Apache HTTP Server 公式ドキュメント](https://httpd.apache.org/docs/)
- [PHP 公式マニュアル](https://www.php.net/manual/ja/)
- [MySQL 公式ドキュメント](https://dev.mysql.com/doc/)
- [WordPress 公式サイト](https://wordpress.org/)
