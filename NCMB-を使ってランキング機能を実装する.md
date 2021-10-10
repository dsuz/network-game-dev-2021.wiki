# Nifty Cloud Mobile Backend (NCMB) を使ってランキング機能を実装する

NCMB には[このような機能](https://mbaas.nifcloud.com/function.htm)がある。

まず、「データストア」機能を使って「ハイスコア ランキング機能」を作ってみる。ランキング機能とはどういう性質があるかというと、「ユーザーに依存しない情報」である。つまり、全てのユーザーに同じ情報を提供しているということである。

このような場合、ユーザーに「ログイン」をさせる必要はない。（今回はランクインした時に名前を入力させる）

今回のような「ユーザーに依存しない情報」を保存・読み込みさせるだけならば、ラムダ式さえ使えれば非常に簡単に機能を作ることができる。

# NCMB のアカウントを作る

1. https://console.mbaas.nifcloud.com/login から「新規登録」をクリックし、アカウントを作ってログインする
2. アプリの新規作成画面に移動するので、ranking と名前を付ける
3. アプリケーションキーとクライアントキーが表示されるので、この画面は開いたままにしておく

# ゲームをインポートする

1. 新しくプロジェクトを作り、[ranking.unitypackage](https://github.com/dsuz/network-game-dev-2021/raw/master/UnityPackages/ranking.unitypackage) をインポートする
2. [NCMB の github リポジトリ](https://github.com/NIFCloud-mbaas/ncmb_unity/releases)から最新版の SDK （Zip ファイル）をダウンロードする
3. ダウンロードした zip ファイルを展開し、得られた unitypackage ファイルをプロジェクトにインポートする
4. SimpleShooter シーンに新しく NCMBSettings という名前のオブジェクトを作る（※）
5. NCMBSettings に NCMB Settings コンポーネントを追加し、Application Key と Client Key を設定する
   - ブラウザに表示された NCMB の画面からコピペする
   - ![](https://user-images.githubusercontent.com/4126881/68544210-1fe98780-0404-11ea-9707-d194d7702bbe.png)
6. ゲームをプレイしてランクインする
7. NCMB にログインして「データストア」から HighScore を見て、データが登録されていることを確認する

（※）名前に依存しているので、必ず "NCMBSettings" という名前のオブジェクトに NCMB Settings コンポーネントを追加すること

# ランキングシステムのみテストする

TestRanking シーンを開いてボタンを押すことで、ランキングのロードとハイスコアの追加を行うことができる。ここでランキングのテストをしながら RankingManager.Entry() と RankingManager.GetRanking() を読むことで、「サーバーへのデータのセーブ・ロード」をどのように実装するか知ることができる。

# 課題

自分の作っているゲームに NCMB を使って「ユーザーに依存しない情報」をセーブ・ロードして、何か機能を作れ。

# 参考

- [NCMB クイックスタート](https://mbaas.nifcloud.com/doc/current/introduction/quickstart_unity.html)
- [ランキングを作る](https://mbaas.nifcloud.com/doc/current/datastore/ranking_unity.html)
- [NCMB サンプル&チュートリアル](https://mbaas.nifcloud.com/doc/current/tutorial/tutorial_unity.html)

