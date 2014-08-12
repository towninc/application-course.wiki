### ワークスペースの作成

Eclipseを起動して上部メニュー「ファイル」→「ワークスペースの切り替え」→「その他」を選択します。

ワークスペースのフォルダで「C:\home\\{Githubアカウント名}\workspace」と入力します。

### Github上のソースコードのチェックアウト

切り替え後のワークスペース上にフォークしたリポジトリをチェックアウトしてください。

「設定」→「チーム」→「Git」

デフォルト・リポジトリ・フォルダを以下に変更します。

C:\home\\{Githubアカウント名}\GitHub

Gitリポジトリから（表示されていなかったら「ウィンドウ」→「ビューの表示」→「その他」のGitからGitリポジトリを選択してOK）

Clone a Git repositoryを選択します。

ロケーションURLに以下を設定して入力値はそのままでローカルに複製を行います。

https://github.com/{Githubアカウント名}/test-portlet.git

エクスプローラーで

C:\home\\{Githubアカウント名}\GitHub\test-portlet

にファイルが複製されることを確認します。

### プロジェクトの作成

「ファイル」→「インポート」→「Gitからプロジェクト」を選択

「ローカル」から該当するプロジェクトを選択作業ディレクトリを選択。ラジオボタンは「既存プロジェクトのインポート」を選択

EGitの使い方は下記URLを参照してください。

http://d.hatena.ne.jp/ishibashits/20110627/1309193856

### Javaのバージョン設定

Javaのバージョンを設定します。

Eclipseの「ウィンドウ」→「設定」から下記設定値にします。

* 「Java」→「コンパイラ」　
* コンパイラー準拠レベル：1.6

### データベースの接続設定

データベースの接続設定を変更してください。

C:\home\\{Githubアカウント名}\GitHub\test-portlet\oms\src\main\webapp\WEB-INF\datasource\dbcp-org001.properties

localhost:5432/aipo_test

↓

localhost:5432/{Githubアカウント名}


### M2_REPO 変数の追加

コマンドプロンプトから以下を実行します。



    mvn eclipse:add-maven-repo -Declipse.workspace=C:\home\\{Githubアカウント名}\workspace