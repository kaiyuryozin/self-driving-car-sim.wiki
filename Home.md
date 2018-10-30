# Welcome to the self-driving-car-sim wiki!
* Udacityの自走車シミュレータへようこそ　　

このシミュレータは、深層学習を使用して道路コースをナビゲートする方法を学習する方法を学生に教えるためにUdacityの自己運転車Nanodegreeのために作られました。 プロジェクトの詳細は[こちら](https://github.com/udacity/CarND-Behavioral-Cloning-P3)。

このリポジトリ内のすべてのアセットにはUnityが必要です。 完全な設定については、以下の手順に従ってください。

# Avaliable Game Builds (Precompiled builds of the simulator)

手順：zipファイルをダウンロードして解凍し、実行可能ファイルを実行します。

バージョン2、2/07/17

  * [Linux](https://d17h27t6h515a5.cloudfront.net/topher/2017/February/58983558_beta-simulator-linux/beta-simulator-linux.zip)  

# Unity Simulator User Instructions

* リポジトリをあなたのローカルディレクトリにクローン化するには、大規模なテクスチャとモデルアセットを適切に引き出すためにGit LFSを使用してください。

* あなたがすでにそれを持っていない場合、無料のゲーム作成エンジンUnityをインストールしてください。すべての資産をロードするには、統合が必要です。

* Load Unity、プロジェクトを終了してロードを選択し、self-driving-car-simフォルダを選択します。

* 左下の[プロジェクト]タブに移動し、[資産/ 1_SelfDrivingCar /シーン]フォルダに移動してシーンをロードします。レイクトラックなどのシーンの1つをロードするには、ファイルLakeTrackTraining.unityをダブルクリックします。シーンがロードされると、マウスを右クリックして回転させ、マウスをスクロールしてズームすることによって、シーンビューイングウィンドウでそのシーンを回ることができます。

* シーンを再生する。表示ウィンドウのすぐ上にあるトップ再生ボタンの矢印をクリックするだけで、いつでもゲームモードにジャンプできます。

* スクリプトを表示します。スクリプトはシミュレータのさまざまな仕組みを動作させるもので、2つの異なるディレクトリに配置されています。最初は、ほとんどがUIとソケット接続に関連するAssets / 1_SelfDrivingCar / Scriptsです。スクリプトの2番目のディレクトリはAssets / Standard Assets / Vehicle / Car / Scriptsで、車とのさまざまなやり取りをすべて制御します。