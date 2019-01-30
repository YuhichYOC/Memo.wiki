## 環境
Ubuntu 18.04  
openjdk-11-jdk  
mysql-server 1 月 30 日時点での最新版  
g++ 1 月 30 日時点での最新版  

***

## 0. インストール前作業
SonarQube 用の MySQL スキーマ・ユーザーを作成  
スキーマ = sonar  
ユーザー = sonar  
![](https://i.imgur.com/64FoPvD.png)  

***

## 1. SonarQube サーバー・Scanner・c/c++ 用プラグイン入手
1-1. SonarQube サーバー, Download ボタンから先に進む  
![](https://imgur.com/uhR1zLo)  
![](https://imgur.com/i9VmWQF)  
  
1-2. c/c++ 用プラグインは GitHub より入手  
![](https://imgur.com/wwQjpNU)  
![](https://imgur.com/erOPm7C)  
  
1-3. Scanner は以下のページより入手  
![](https://imgur.com/borTthB)  

***

## 2. SonarQube サーバーの準備
2-1. 手順 1-1 でダウンロードした SonarQube サーバーを任意のディレクトリに解凍  
2-2. SonarQube サーバー → MySQL へ接続するためユーザー名・パスワード・接続文字列を properties ファイルに記述  
サーバーの properties ファイルは以下の場所に存在する  
![](https://imgur.com/T0pkzP5)  
修正前  
![](https://imgur.com/jrHjEfa)  
修正後  
![](https://imgur.com/3M4pVJ9)  
2-3. プラグインの配置  
手順 1-2 でダウンロードした c/c++ 用プラグインを以下のディレクトリに配置  
![](https://imgur.com/Wh7aZXE)  
2-4. 手順 1-3 でダウンロードした Scanner を任意のディレクトリに解凍  
.profile もしくは .bashrc ファイルを修正し /bin ディレクトリのパスを通す  

***

## 3. SonarQube サーバーの起動
起動確認を行う  
9000 番ポートに Web ブラウザでアクセスすると SonarQube が用意したページを閲覧できる  
![](https://imgur.com/uSGDsx3)  
![](https://imgur.com/BaAko3x)  
![](https://imgur.com/j4p6354)  
MySQL への接続に失敗していると、トップページの一番下に黄色背景の警告メッセージが表示される  
![](https://imgur.com/u8Lk0xS)  

***

## 4. プロジェクト作成
解析対象のソースを格納するためのプロジェクトを新規作成する  
管理者ログインを行う  
ユーザー名・パスワードは、初期設定で admin / admin となっている  
![](https://imgur.com/lZWmGSE)  
最初のプロジェクトは以下の画面中央のボタンより作成できる  
![](https://imgur.com/seys5v0)  
プロジェクトの作成には Project Key, Display Name, Token の作成が必要  
Project Key, Display Name の設定  
![](https://imgur.com/ntf1fRz)  
Token の発行画面  
![](https://imgur.com/N8Whgbo)  
![](https://imgur.com/AuNY2GQ)  
![](https://imgur.com/0fl1M4c)  
![](https://imgur.com/kJE3Eqk)  

***

## 5. Scanner 実行の準備
解析対象のソースコードを保管しているディレクトリに sonar-project.properties ファイルを作成  
![](https://imgur.com/iBMS42b)  

***

## 6. Scanner 実行
手順 5 で sonar-project.properties ファイルを作成したディレクトリで sonar-scanner コマンドを実行  
![](https://imgur.com/dQrnfmY)  

***

## 出力 : Web ブラウザで解析結果を参照
![](https://imgur.com/plSwjCQ)  
![](https://imgur.com/Aj97L4f)  
![](https://imgur.com/4s4EXZH)  
![](https://imgur.com/zXnPQHV)  
