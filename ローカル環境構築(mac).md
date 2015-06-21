##  概要
1. 事前準備
2. ソースコード取得
3. 各ミドルウェアインストール／初期設定
4. ビルド／デプロイ
5. 各ミドルウェアの起動

***
### 1. 事前準備

#### Homebrewのインストール

* Xcodeのインストール

    [https://itunes.apple.com/jp/app/xcode/id497799835?mt=12](https://itunes.apple.com/jp/app/xcode/id497799835?mt=12)

* Command Line Tools for Xcodeのインストール
```
   $ xcode-select --install
```
* homebrew本体のインストール
```
   $ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)”
```
* インストール診断
```
   $ brew doctor
```

#### Java6のインストール
　　[https://support.apple.com/kb/DL1572?locale=ja_JP&viewlocale=ja_JP](https://support.apple.com/kb/DL1572?locale=ja_JP&viewlocale=ja_JP)

#### rootユーザーを有効にする
　　[https://support.apple.com/ja-jp/HT204012](https://support.apple.com/ja-jp/HT204012)




***
### 2. ソースコード取得
#### ワークスペースの作成
```
   $ mkdir -p /Users/{ユーザー名}/Documents/workspaces/ecareerjs/work/
```

#### Github for Macのインストール
　　[https://mac.github.com/](https://mac.github.com/)

#### ワークスペースにGithubからソースコードをclone

***
### 3. 各ミドルウェアのインストール／初期設定
#### Apacheのインストール／初期設定
* インストール

   YosemiteからApache2.4がインストールされているため、別途2.2をインストールする必要がある

```
   $ brew tap homebrew/dupes
   $ brew tap homebrew/apache
   $ brew install httpd22
```

```
   $ apachectl -v
   Server version: Apache/2.2.29 (Unix)   
```
   ※インストール完了後、上記で2.2.29となっていればインストール完了

* 設定ファイルの配置

  以下よりファイルを取得

  [https://github.com/sbhc/tools/blob/master/ecjs/apache/](https://github.com/sbhc/tools/blob/master/ecjs/apache/)


   取得した設定ファイルを配置
```
   $ cp tools/ecjs/apache/httpd.conf /usr/local/etc/apache2/2.2/
   $ cp tools/ecjs/apache/extra/httpd-ssl.conf /usr/local/etc/apache2/2.2/extra/
   $ cp tools/ecjs/apache/extra/httpd-vhosts.conf /usr/local/etc/apache2/2.2/extra/
   $ cp tools/ecjs/apache/extra/workers.properties /usr/local/etc/apache2/2.2/extra/
```

* https接続用のキーペア作成

```
   $ sudo su - 
   # mkdir /usr/local/etc/apache2/ssl
   # cd /usr/local/etc/apache2/ssl
   # ssh-keygen -f server.key
   # openssl req -new -key server.key -out request.csr
   # openssl x509 -req -days 365 -in request.csr -signkey server.key -out server.crt
```

* mod_jk.soの用意

　　以下よりソースをDLして解凍する

　　[tomcat-connectors-1.2.40-src.tar.gz](http://www.apache.org/dist/tomcat/tomcat-connectors/jk/tomcat-connectors-1.2.40-src.tar.gz)

```
   # cd tomcat-connectors-1.2.40-src/native/
   # ./configure CFLAGS='-arch x86_64' APXSLDFLAGS='-arch x86_64' --with-apxs=/usr/local/bin/apxs
   # make
   # make install
   # cd apache-2.0/
   # cp mod_jk.so /usr/local/Cellar/httpd22/2.2.29/libexec/
```

#### Tomcatのインストール／初期設定

* tomcat7のダウンロード・解凍

  [apache-tomcat-7.0.62.tar.gz](http://ftp.jaist.ac.jp/pub/apache/tomcat/tomcat-7/v7.0.62/bin/apache-tomcat-7.0.62.tar.gz)

```
   $ mv apache-tomcat-7.0.62 ~/Documents/workspaces/ecareerjs/tomcat
```

設定ファイルの配置
```
   $ mkdir -p ~/Documents/workspaces/ecareerjs/tomcat/shared-lib/conf
   $ cp ~/Documents/workspaces/ecareerjs/work/ecjs/build/properties/* ~/Documents/workspaces/ecareerjs/tomcat/shared-lib/conf/
```

設定ファイルの修正
```
   $ vi Documents/workspaces/ecareerjs/tomcat/conf/catalina.properties 
   
   ※以下の記述を修正する
　　shared.loader=
    ↓
   shared.loader=${catalina.home}/shared-lib/*.jar,${catalina.home}/shared-lib/conf
```


#### PostgreSQLのインストール／初期設定

* postgreSQL9.0のインストール
```
   $ brew tap homebrew/versions
   $ brew install homebrew/versions/postgresql9
```

* バージョン確認
```
   $ psql --version
```

* DB初期設定
```
   $ export PGDATA=/usr/local/var/postgres 
   $ pg_ctl initdb -o "--locale=C --encoding=UTF8"
   $ /usr/local/Cellar/postgresql9/9.0.22/bin/pg_ctl -D /usr/local/var/postgres -l logfile start
   $ createdb pis
   $ psql -d pis -f Documents/workspaces/ecareerjs/work/ecjs/database/main/sql/001.create-role.sql 
```

* dunpデータを取得

* dumpデータからDB構築
```
   $ pg_restore -d pis pis_dump
```

#### muleESBのインストール／初期設定

* 以下よりミドルウェアをダウンロード

  [https://github.com/sbhc/tools/blob/master/ecjs/](https://github.com/sbhc/tools/blob/master/ecjs/)

* ダウンロードしたミドルウェアを配置
```
   $ mv Downloads/mule-standalone-3.2.1 ~/Documents/workspaces/ecareerjs/mule
```


#### ActiveMQのインストール／初期設定
* 以下よりミドルウェアをダウンロード

  [https://github.com/sbhc/tools/blob/master/ecjs/](https://github.com/sbhc/tools/blob/master/ecjs/)

* ダウンロードしたミドルウェアを配置
```
   $ mv Downloads/apache-activemq-5.11.1 ~/Documents/workspaces/ecareerjs/activemq
```


#### Antのインストール／初期設定

* 以下よりミドルウェアをダウンロード

  [apache-ant-1.9.5-bin.tar.gz](http://ftp.jaist.ac.jp/pub/apache//ant/binaries/apache-ant-1.9.5-bin.tar.gz)

* ダウンロードしたミドルウェアを配置
```
   $ mv Downloads/apache-ant-1.9.5 ~/Documents/workspaces/ecareerjs/ant
```


***
### 4. ビルド／デプロイ
#### 環境変数の追加
```
   $ export JAVA_HOME=/Library/Java/Home 
   $ export PGDATA=/usr/local/var/postgres 
   $ export ANT_HOME=/Users/{ユーザー名}/Documents/workspaces/ecareerjs/ant 
   $ export CATALINA_HOME=/Users/{ユーザー名}/Documents/workspaces/ecareerjs/tomcat 
   $ export ACTIVEMQ_HOME=/Users/{ユーザー名}/Documents/workspaces/ecareerjs/activemq 
   $ export MULE_HOME=/Users/{ユーザー名}/Documents/workspaces/ecareerjs/mule 
   $ export PATH=$PATH:$CATALINA_HOME/bin:$ANT_HOME/bin:$ACTIVEMQ_HOME/bin:$MULE_HOME/bin
```

#### WEBアプリのビルド／デプロイ
* デプロイツールのダウンロード

　　[https://github.com/sbhc/tools/blob/master/ecjs/deploy.zip](https://github.com/sbhc/tools/blob/master/ecjs/deploy.zip)

* デプロイツールの配置／設定
```
   $ mv deploy Documents/workspaces/ecareerjs/work/ecjs/
   $ vi Documents/workspaces/ecareerjs/work/ecjs/deploy/build.properties

   ※以下の「{ユーザー名}」の記述を環境に合わせて修正
   catalina.home=/Users/{ユーザー名}/Documents/workspaces/ecareerjs/tomcat
```

* デプロイ

```
   $ cd Documents/workspaces/ecareerjs/work/ecjs/deploy/
   $ ant all_review
```

#### muleアプリのビルド／デプロイ

* トランザクションメール配信系のmuleアプリをビルド／デプロイ
```
   $ cd ~/Documents/workspaces/ecareerjs/work/ecjs/infra-mule-mail-send/
   $ ant all_review
   $ cp target/deploy/infra-mule-mail-send.zip ~/Documents/workspaces/ecareerjs/mule/apps/

   $ cd ~/Documents/workspaces/ecareerjs/work/ecjs/infra-mule-mail-template/
   $ ant all_review
   $ cp target/deploy/infra-mule-mail-template.zip ~/Documents/workspaces/ecareerjs/mule/apps/
```

***
### 5. 各ミドルウェアの起動
#### PostgreSQLの起動

```
   $ /usr/local/Cellar/postgresql9/9.0.22/bin/pg_ctl -D /usr/local/var/postgres -l logfile start
```

#### ActiveMQの起動

```
   $ activemq start
```

#### muleESBの起動

```
   $ mule start
```

#### Apacheの起動

```
   $ sudo su - 
   # apachectl configtest
   # apachectl start
```

#### Tomcatの起動

```
   $ startup.sh
```

* 起動確認

  [http://localhost](http://localhost)

  [https://localhost](https://localhost)
