NCMB には「認証」の機能がある。「認証」とは、「ユーザーを識別する機能」である。一般的にはアカウント名とパスワードを入力させることで、ユーザーを識別する。

サーバー側のユーザー データベースにはユーザー毎に自分で好きなデータを保存することができる。今回は文字列を保存するが、ここに json 等でシリアライズしたデータをセーブ・ロードすれば、進行状況をサーバーに保存したり、ログインしたら自分のデータを読み込み、そのデータを元に処理することができる。

# 準備・動作確認

1. [NCMB のログインページ](https://console.mbaas.nifcloud.com/login) から NCMB にログインし、アプリケーションがあれば「アプリ設定」から 「API キー」の「アプリケーションキー」と「クライアントキー」をコピーできる状態にする
   - アプリケーションがなければ新しく作る
3. [NCMB の SDK ダウンロードページ](https://mbaas.nifcloud.com/doc/current/introduction/sdkdownload_unity.html) から「github 上のリリースページ」を開き、最新版の SDK をダウンロードしてプロジェクトにインポートする
   - SDK は zip でダウンロードされてくるので、展開して .unitypackage ファイルをインポートすること
4. [userauth.unitypackage](https://github.com/dsuz/network-game-dev-2021/raw/master/UnityPackages/userauth.unitypackage) をダウンロードしてプロジェクトにインポートする
5. /Assets/2 UserAuth/UserManager シーンを開き、以下の設定をする
   - NCMBSettings オブジェクトに追加されている NCMBSettings コンポーネントの Application Key, Client Key に、NCMB のアプリ設定からアプリケーションキーとクライアントキーをコピペする
   - NCMB ではこのコンポーネントを「NCMBSettings」という名前のオブジェクトに追加しなければならない
     - 従ってオブジェクト名を変更してはいけない
   - ![](https://user-images.githubusercontent.com/4126881/68544210-1fe98780-0404-11ea-9707-d194d7702bbe.png)
6. Console を見ながら以下の操作をする
   1. Registration ボタンを押してユーザー登録 (Register) をする
   2. 左ペインの Login ボタンを押してログイン (Login) する
   3. User Information ボタンを押してメールアドレス（実在のもの）とカスタムデータを更新（Update）する
   4. Logout ボタンを押してログアウトする
   5. 左ペインの Login ボタンを押してログイン (Login) する
   6. Reset Password ボタンを押してパスワードをリセットするためのリンクを送る（Send Email）
   7. メールを受信してパスワードをリセットする
7. 一通り操作したら、NCMB のアプリの設定から「会員管理」にナビゲートする
   - 登録した会員情報が見られることを確認する

# 仕組み・用語について

1. ユーザー管理の仕組みはすべて [UserManager.cs](https://github.com/dsuz/network-game-dev-2021/blob/master/Assets/2%20UserAuth/UserManager.cs) に実装されており、各ボタンを押すとそれぞれに対応したメソッドを呼び出している
2. この機能は [会員管理 - 基本的な使い方](https://mbaas.nifcloud.com/doc/current/user/basic_usage_unity.html) の内容を実装している
3. 各クラス・メソッド等の細かい仕様は [SDK リファレンス](https://mbaas.nifcloud.com/assets/sdk_doc/unity/Help/index.html) に載っている

# 課題１

現在のユーザー管理のシーンに「退会処理（ユーザー情報を削除する）機能」を追加せよ。

ヒント: [NCMBUser.DeleteAsync()](https://mbaas.nifcloud.com/assets/sdk_doc/unity/Help/classNCMB_1_1NCMBUser.html#ac2ea1c993d78e751831176897ef89369) を使う

# 課題２

現在のシーンでは、「ユーザー名・パスワードでの認証」を行っている。これを NCMB でいう「メールアドレス認証」を使って認証するように修正せよ。

NCMB の「メールアドレス認証」とは、以下の流れでユーザー登録を行う仕組みのことである。

1. メールアドレスを入力してユーザーを登録する
2. メールアドレスに会員登録のための URL が送信される
3. URL にアクセスして会員登録を完了する
4. メールアドレス + パスワードの組み合わせでログインする

ヒント: まず [メールアドレス認証](https://mbaas.nifcloud.com/doc/current/user/authorize_email_unity.html) のページを見て、NCMB のダッシュボードからアプリの「メールアドレス認証」を有効にすること。実装方法についてはその後に説明がある。