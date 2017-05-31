### Eclipseの起動

Terminalで以下を入力してEclipseを起動しよう

    /Applications/Eclipse.app/Contents/MacOS/eclipse  -data ~/Documents/aipo/intern/

Aipoの基礎編と実践編では使用するワークスペースが異なります。必要に応じて切り替えます。

基礎編：~/Documents/aipo/intern/

実践編：~/Documents/aipo/workspace/


## リポジトリのプル

次にEclipseでブランチをmasterに切り替えてPullします。

Eclipseのプロジェクトを右クリック「チーム」→「ブランチ」→「master」に切り替えてからEclipseの「チーム」→「Pull」を選択します。

### Aipoのビルド

Eclipseでプロジェクトを右クリック「StartExploler」→「Start SHell Here」からTerminalを開いてコンパイルコマンド

    mvn install

を入力してください。

コンパイルが完了したら、Eclipseで「プロジェクト」→「クリーン」でEclipseからもソースをコンパイルしてソースの赤い警告が消えることを確認してください。

ワークスペース上でプロジェクトを右クリック→「リフレッシュ」をクリックしてください。

### Dockerの起動

Eclipseでプロジェクトを右クリック「StartExploler」→「Start SHell Here」からTerminalを開いてコンパイルコマンド

    docker-compose up -d

を入力してください。


### ブラウザでの確認

環境が構築できたら

http://localhost:8080/

へブラウザでアクセスしてください。

管理者権限でログインした後、任意のユーザーを追加してログインします。

マイページの「設定」からTestポートレットを追加して、「Test追加」からデータの登録を行ってみます。

この機能の拡張にチャレンジします。

**管理者権限アカウント**

ID:admin

パスワード:admin

データベースはマシンごとに別になっているため、マシンが変わるごとにユーザーを登録しなおす必要があります。