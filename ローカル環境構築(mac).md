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

* 初期設定



#### Tomcatのインストール／初期設定
#### PostgreSQLのインストール／初期設定
#### muleESBのインストール／初期設定
#### ActiveMQのインストール／初期設定
#### Antのインストール／初期設定

***
### 4. ビルド／デプロイ
#### 環境変数の追加
#### ソースコードのビルド
#### ソースコードのデプロイ

***
### 5. 各ミドルウェアの起動
#### PostgreSQLの起動
#### ActiveMQの起動
#### muleESBの起動
#### Apacheの起動
#### Tomcatの起動