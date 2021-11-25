# 今回のテーマ

- 以下を活用したターンベースのゲームの作り方を学ぶ
  - Photon.Pun.UtilityScripts.PunTurnManager クラス
  - Photon.Pun.UtilityScripts.IPunTurnManagerCallbacks インターフェイス

# プロジェクトのない人は

1. 新しい 3D プロジェクトを作る
2.  [Photon のダッシュボード](https://dashboard.photonengine.com/)にアクセスして Photon Realtime のアプリケーションを作り、Application ID (AppId) をコピーする 
3.  Asset Store から [PUN2 - Free](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) をインポートする 
4. AppId の入力ダイアログが表示されるので、コピーした AppId を貼り付ける
   - この時に AppId を貼り付けなかった場合は、Project から PhotonServerSettings というアセットを探し、Inspector から設定する

# 準備・動作確認

1. プロジェクトはこれまでこの授業で使っていたプロジェクトを引き続き使ってよい
2. [NetworkTicTacToe.unitypackage](https://github.com/dsuz/network-game-dev-2021/raw/master/UnityPackages/NetworkTicTacToe.unitypackage) をプロジェクトにインポートする
3. Unity Editor で /Assets/3 TurnBased/TicTacToe シーンを開く
4. Scenes In Build の 0 番に TicTacToe シーンを追加する
5. ビルドして、Unity とビルドしたアプリケーションとで通信できることを確認する
   - 以下が確認できれば期待通りに動いている
     - マス目をクリックすると〇/×が両方のクライアントに表示される
     - ボタンをクリックすると〇/×が確定し、相手にターンが移る

# 仕組み・用語について

1. ターンベースのゲームを作るために、以下のクラス・インターフェイスを使う

   - [Photon.Pun.UtilityScripts.PunTurnManager クラス](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_utility_scripts_1_1_pun_turn_manager.html)（コンポーネント）
   - [Photon.Pun.UtilityScripts.IPunTurnManagerCallbacks インターフェイス](https://doc-api.photonengine.com/en/pun/v2/interface_photon_1_1_pun_1_1_utility_scripts_1_1_i_pun_turn_manager_callbacks.html)

2. 上記のクラス・インターフェイスで提供する「ターン」の機能とは、「１ターンですべてのプレイヤーの行動が終わったら、次のターンになり、ターン２となる」という意味である

   - 従って、単に「ターン」という場合は、「すべてのプレイヤーが１回行動することができるフェーズ」を表す
   - 今回は「プレイヤーを交互に行動させる」タイプのターンベースゲームであるが、「ターン」という言葉と区別するために、「各プレイヤーが一回行動するフェーズ」の事は「自分のターン」と呼ぶ
   - ![](https://user-images.githubusercontent.com/4126881/68190975-d3600f80-fff1-11e9-8492-de9d41d1f006.png)

   

# 実装方法

ターンベースゲームに必要な機能を実装するには、以下を行う必要がある。

## 「自分のターン」は終了せずにメッセージを送る

各プレイヤーは [PunTurnManager.SendMove(object move, bool finished)](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_utility_scripts_1_1_pun_turn_manager.html#a375e2bed300efd55ea86ca8829b13327) メソッドを呼ぶことで各クライアントにメッセージを送ることができる。この時、送りたいメッセージを引数 move に渡す。引数 finished に false を渡すことで、「自分のターン」は終了せずにメッセージのみを送ることができる。

今回の TicTacToe では、「自分のターン」が終了するまでは〇/×を置く位置を何度も変えることができるが、これは「自分のターン」を終了せずにメッセージを送って実現している。

PunTurnManager.SendMove() を呼ぶと、コールバック関数 IPunTurnManagerCallbacks.OnPlayerMove() が呼ばれ、引数としてメッセージを受け取ることができる。コールバック関数は自分自身を含む全てのクライアントで呼ばれることに留意すること。

なお、引数 move は object 型であるが、基本的な型のオブジェクトは入れることができる。しかし、自分で作ったクラスを入れたい場合はシリアル化・逆シリアル化の処理を自分で作らなくてはならない。（大抵は json にシリアライズしてメッセージを送受信するでしょう）

## 「自分のターン」の終了を通知する

各プレイヤーは、そのターンでの自分の行動を終了する時、[PunTurnManager.SendMove(object move, bool finished)](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_utility_scripts_1_1_pun_turn_manager.html#a375e2bed300efd55ea86ca8829b13327) に引数 finished に true を渡すことで、自分のターンの終了を知らせることができる。

今回は [TicTacToeManager.cs:109](https://github.com/dsuz/network-game-dev-2021/blob/master/Assets/3%20TurnBased/TicTacToeManager.cs#L109) でそれをしている。

## ターン関連のコールバック関数を実装する

[IPunTurnManagerCallbacks インターフェイス](https://doc-api.photonengine.com/en/pun/v2/interface_photon_1_1_pun_1_1_utility_scripts_1_1_i_pun_turn_manager_callbacks.html)には、以下の「イベント発生時に呼び出されるコールバック関数」が定義されているので、それを実装する。

- OnTurnBegins(int turn)
  - ターンが始まった時に呼ばれる
  - turn でターン番号が渡される
  - ターン番号は 1 から始まり、2, 3, 4, ... とターン毎にインクリメントする
- OnPlayerFinished(Photon.Realtime.Player player, int turn, object move)
  - プレイヤーがそのターンでの自分の行動（自分のターン）を終了した時に呼ばれる
  - プレイヤーは自分のターンを終了する時、PunTurnManager.SendMove 関数の第二引数に true を渡して呼び出す
  - player には行動を終了したプレイヤーの情報が渡されてくる
  - move には PunTurnManager.SendMove 関数の第一引数に渡した値が渡されてくる
- OnPlayerMove(Photon.Realtime.Player player, int turn, object move)
  - プレイヤーが PunTurnManager.SendMove を「自分のターンを終了せずに」呼んだ時に呼ばれる
- OnTurnCompleted(int turn)
  - 全てのプレイヤーが「自分のターン」を終了し、「ターン」が終了した時に呼ばれる
- OnTurnTimeEnds(int turn)
  - PunTurnManager.TurnDuration に設定した「ターンの制限時間（秒）」が経過した時に呼ばれる
  - PunTurnManager.TurnDuration に 0 を設定して無制限にすることはできない

今回は  [LaserCannonController.cs:88-158](https://github.com/dsuz/network-game-dev-2nd-half-2019/blob/eae5e4bfc9f69a5465f29e28ace0fc4b32ab5017/Assets/TurnBased/LaserCannonController.cs#L88-L158) に実装している。

## PunTurnManager コンポーネントを準備する

PunTurnManager はコンポーネントであるため、適当な GameObject に追加して準備しておく必要がある。また、自分のターン終了を通知する時にはコンポーネントのインスタンスに対して SendMove 関数を呼ぶ必要がある。

この時に注意することは以下の通り。

- PunTurnManager コンポーネントはルーム入室後に Active/enabled にすること
  - そうしないとエラーが出力される
  - そのためには以下のどちらかの方法をとる
    - PunTurnManager コンポーネントを GameObject に追加しておき、ルーム入室後にコンポーネントを enabled にする
    - ルーム入室後に GameObject.AddComponent 関数を使って PunTurnManager コンポーネントを追加する
  - 今回は前者の方法を取っていて、[NetworkGameManagerTurnBased.cs:98-99](https://github.com/dsuz/network-game-dev-2021/blob/master/Assets/3%20TurnBased/NetworkGameManagerTurnBased.cs#L98-L99) でそれをしている

## PunTurnManager のインスタンスに対してコールバックのリスナーを登録する

[PunTurnManager.TurnManagerListener](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_utility_scripts_1_1_pun_turn_manager.html#adc5120128eb528b2002bbe7031f81527) に、IPunTurnManagerCallbacks インターフェイスを継承したクラスのインスタンスを代入する。これにより、そのインスタンスでは先で実装したターン関連のコールバック関数が呼ばれるようになる。

今回は [NetworkGameManagerTurnBased.cs:100](https://github.com/dsuz/network-game-dev-2021/blob/master/Assets/3%20TurnBased/NetworkGameManagerTurnBased.cs#L100) でそれをしている。

## まとめ

![](https://user-images.githubusercontent.com/4126881/68197214-31462480-fffd-11e9-8e24-baa3517b308f.png)

# 課題

現在の TicTacToe シーンに対して以下の修正をせよ。

- 現状では勝敗判定が正しく機能しておらず、真ん中の行が揃った時のみ勝利判定される。これを三目並べとして正しい勝敗判定をするように修正せよ。