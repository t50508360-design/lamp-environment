# LAMP環境の構築

Ubuntu上でLAMP環境を構築した際の作業記録です。

## 概要

Ubuntu環境にApache、MySQL、PHPを導入し、Webサーバーとデータベースが連携する環境を構築しました。

また、VirtualHostによる複数Webサイトの公開や、WordPressの導入・動作確認も行いました。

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
- Apacheのインストールと起動設定
- VirtualHostによる2つのWebサイトの公開
- `/etc/hosts`を編集してローカルドメインを設定
- ブラウザから各Webサイトへのアクセスを確認

### 3. PHPの導入
- PHP 7.4のインストール
- Apache上でPHPを実行するための設定
- `phpinfo()`による動作確認

### 4. MySQLの構築とPHPとの連携
- MySQL 8.0のインストール
- データベースとテーブルの作成
- 専用ユーザーの作成とアクセス権限の設定
- PHPからMySQLに接続し、登録したデータをWebページに表示

### 5. WordPressの導入
- WordPressのダウンロードと配置
- WordPress用データベースの作成
- 初期設定とブログ記事の投稿
- ブラウザから記事が表示されることを確認

## 発生した問題と解決

### 日本語の文字化け

VirtualHostで公開したWebページで日本語が文字化けする問題が発生しました。

HTMLファイルの文字コード指定を確認し、`head`要素内に以下の記述を追加しました。

```html
<meta charset="UTF-8">
```

修正後、日本語が正常に表示されることを確認しました。

### ドメイン名の変更

初期動作確認用のドメイン名から、課題で指定されたドメイン名へ変更しました。

ApacheのVirtualHost設定ファイル、Webサイトのディレクトリ、`/etc/hosts`の記述を修正し、再設定後にアクセスできることを確認しました。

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
