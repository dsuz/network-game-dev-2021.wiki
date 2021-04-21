# 今回やること

- Photon を使ってサンプルゲームを動かしてみる
- この科目でやることの大まかな流れを説明する
- 簡単なアプリを動かして、どうやって作るかを説明する

# Photon のサンプルゲームを動かしてみる

やることは大まかに以下になります。

1. Photon のユーザー登録をする
2. Photon のサイトでアプリケーションを作り、アプリケーション ID を取得する
3. （SDK + サンプル）のアセットをプロジェクトにインポートする
4. インポートしたプロジェクトが動くようにセットアップし、ビルドして動かす

## （SDK + サンプル）のアセットをプロジェクトにインポートする

1. 新しくプロジェクトを作る
   - 日本語ではなく半角英数のみでプロジェクト名をつけましょう
     - 日本語のプロジェクト名でネットワークがうまく動かなかったことがあるためです
   - 2D/3D はどちらでもよいが、3D を選んでおくとよいかもしれない
2. 作ったプロジェクトにアセットストアから [PUN 2 - FREE](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) をインポートする

## Photon のユーザー登録をする

1. ブラウザで [photon のサイト](https://www.photonengine.com/ja/photon) を開き、ユーザー登録してサインインする

## Photon のサイトでアプリケーションを作り、アプリケーション ID を取得する

1. サインインしたら右上のアバターをクリックしてアプリケーション設定画面に行き、新しいアプリケーションを作る
2. アプリケーションを２つ作り、とりあえず以下のように設定する
   - Photon の種別: Photon Realtime, アプリケーション名: test realtime
   - Photon の種別: Photon Chat, アプリケーション名: test chat
3. 作ったアプリケーションのアプリケーション ID がどこに表示されるか確認しておくこと
   - このアプリケーション ID が後で必要になるためです

## インポートしたプロジェクトが動くようにセットアップし、ビルドして動かす

1. PUN 2 - FREE のインポートが完了すると PUN Setup が表示されるので、ここで先ほど作った Photon Realtime のアプリケーションの ID をコピペする
   - ここで誤って Skip してしまった場合も、あとで設定できるので問題ありません
2. Project から PhotonServerSettings という名前のアセットを探して選択し、Inspector から App Id Realtime と App Id Chat にそれぞれアプリケーション ID をコピペする
   - なお、PhotonServerSettings に Realtime の App Id が入っていないと実行できません
   - これで、Unity のアプリケーションと Photon のサーバーが通信する準備ができた
3. Window メニューの Photon Unity Networking の下にどういう項目があるかをチェックしておくこと
4. メニューの Window > Photon Unity Networking > Configure Demos (build setup) を選ぶ
   - これを選ぶと、ビルドして動かせるように Build Settings の Scenes In Build にサンプルのシーンが追加される
5. Build Settings を開いて Scenes In Build にシーンが追加されていることを確認して、Windows アプリケーションをビルドする
6. ビルドできたら、ビルドしたアプリケーションを <u>2つ</u> 起動してネットワークゲームができることを確認する
   - Basics と Feature Demos を遊んでみるとよいでしょう
7. 一通り操作方法がわかったら、Realtime/Chat アプリケーションの ID を共有し、互いにネットワーク接続してアプリケーションを動かしてみましょう

# この科目でやることの大まかな流れ

この科目では「ネットワークゲーム」を扱います。ミドルウェアには Photon と NCMB (Nifty Cloud Mobile Backend) を使います。それぞれのミドルウェアには以下のような機能があります。

1. Photon
   - Transform を同期する
   - Rigidbody を同期する
   - Animator Controller のパラメーターを同期する
   - 別のクライアント アプリケーションの関数を呼び出す (RPC, Remote Procedure Call)
   - クライアントをまたがったイベントを発行する
   - クライアントをまたいでターンを管理する
2. NCMB
   - データ保存機能
   - ログイン機能と、ユーザーデータの保存
   - 様々な認証方式（ユーザー ID やメールアドレス、また Twitter, Facebook でのログインなど）

ネットワークゲームはこれらの機能を組み合わせてルールや機能を作っていきます。

前期ではそれぞれの機能を使って小さなものを作っていく予定ですが、後期はこれらを組み合わせて「ネットワークゲーム」を作っていきます。ネットワークゲームを作るのは一人ではとても難しいため、グループに分かれてグループごとに一つのゲームを作っていきます。

複数人開発になるため、git, SourceTree, プロジェクト管理なども合わせて学んでいきます。

# シンプルなネットワークアプリケーションを動かしてみる

サンプルアプリケーションは複雑なので、学習のためにシンプルなネットワークアプリケーションをセットアップし、それを使って仕組みを学んでいきます。

## シンプルなネットワークアプリケーションをセットアップする

1. Build Settings の Scenes In Build を全て削除する
2. [PhotonRealTime101.unitypackage](https://github.com/dsuz/2019-1st-term-network-game-development/raw/master/UnityPackages/PhotonRealTime101.unitypackage) をダウンロードして今回作業したプロジェクトにインポートする
3. Build Settings の Scenes In Build に、インポートした GameScene を追加する
4. 必要に応じて App ID を設定する
5. アプリケーションをビルドする
6. ビルドしたアプリケーションと Unity Editor 上で同時に実行して、互いに通信できることを確認する

## アプリケーションの仕組みを理解する

解説は [こちら](https://github.com/dsuz/network-game-dev-2nd-half-2019/wiki/3rd-term-1st-week#%E4%BB%95%E7%B5%84%E3%81%BF%E3%82%92%E7%90%86%E8%A7%A3%E3%81%99%E3%82%8B) を参照。

# 学習リソース

- [Photon Unity Networking チュートリアル](https://doc.photonengine.com/ja-jp/pun/current/demos-and-tutorials/pun-basics-tutorial/intro)