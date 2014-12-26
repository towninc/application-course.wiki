### Eclipseの起動

コマンドプロンプトで以下を入力してEclipseを起動しよう

    /Applications/Eclipse.app/Contents/MacOS/eclipse  -data ~/Documents/aipo/intern/

Aipoの基礎編と実践編では使用するワークスペースが異なります。必要に応じて切り替えます。

基礎編：~/Documents/aipo/intern/

実践編：~/Documents/aipo/workspace/

### Aipoのビルド

Eclipseでプロジェクトを右クリック「外部で開く」→「コマンド・プロンプト」からコマンドプロンプトを開いてコンパイルコマンド

    mvn install

を入力してください。

コンパイルが完了したら、Eclipseで「プロジェクト」→「クリーン」でEclipseからもソースをコンパイルしてソースの赤い警告が消えることを確認してください。

ワークスペース上でプロジェクトを右クリック→「リフレッシュ」をクリックしてください。

### Tomcatの起動

ワークスペース上でプロジェクトを右クリック→「Tomcatプロジェクト」→「コンテキスト定義を更新」をクリックしてください。

EclipseのTomcatプラグインの起動ボタンをクリックしてください。


### ブラウザでの確認

環境が構築できたら

http://localhost:8080/aipo/

へブラウザでアクセスしてください。

管理者権限でログインした後、任意のユーザーの追加をしてログインし、Testポートレットへデータの登録を行ってみます。

**管理者権限アカウント**

ID:admin

パスワード:admin