Aipo開発の基礎知識を身に付けるトレーニングコース

# Welcome to the aipo-training Course!

目的
------

* Testポートレットを拡張することで、Aipoでの開発方法および実装方法を勉強します。
* Testポートレット機能を拡張してブックマーク機能を作ります。

成果物提出方法
------

インターンの成果物はGithub上へのプッシュをもって提出としています。


事前準備
------

1. Githubのアカウント取得
  * Githubのアカウントをお持ちでない方は [アカウントを作成](https://github.com/join)してください。


2. テストポートレットリポジトリのフォーク
  * [テストポートレットのリポジトリ](https://github.com/aipocom/test-portlet)をフォークしてください。


フォークした自分のリポジトリに対して拡張・プッシュを行っていきます。

開発環境構築
------
[スタートガイド](http://doc.aipo.com/startguide/)による環境構築が完了した状態に対してインターン用の環境を構築します。

最終的に以下の様なフォルダ構成になるように構築を行っていきます。

> C:\home\\{Githubアカウント名}\workspace

> C:\home\\{Githubアカウント名}\GitHub

> C:\home\\{Githubアカウント名}\apache-tomcat-6.x.xx

1. [[Eclipseの準備]]
1. [[Tomcatの準備]]
1. [[PostgreSQLの準備]]
1. [[Aipoのビルド]]
1. [[ブラウザでの確認]]


Aipoの構造
------

AipoにおけるMVCはそれぞれ以下のようになっています。

* Model：XXXResultData.java(Modelの操作にはXXXSelectData.javaを使用)
* View：Velocity（xxx.vm等）
* Controller：XXXAction.java、XXXScreen.java

AipoはJetspeedというフレームワークをベースにしています。
また、ORMにCayenneを使っています。

目次
------

1. **[[1日目]]**
2. **[[2日目]]**
3. **[[3日目]]**
4. **[[4日目]]**

付録
------

**開発環境構築手順**

自分のPCに開発環境を構築する際などに参考にしてください。

http://doc.aipo.com/startguide/

**テストアプリの作成手順**

http://doc.aipo.com/create_app/

**テストアプリの成果物**

https://github.com/aipocom/test-portlet