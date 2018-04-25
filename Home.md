# VGM Player (RasPi to RE Modele Interface 向け, C言語バージョン)

## 概要
* RasPi to RE Module Interface 向けの VGM プレーヤーです。

## ビルド方法

1. WiringPi をインストールする。（必要であれば）
   ```
   $ sudo apt-get install wiringpi
   ```

1. このリポジトリ（開発中のブランチ）をクローンする。
   ```
   $ git clone -b develop https://github.com/tettoon/vgmplayer-rpi-re-c.git
   ```

1. ビルドする。
   ```
   $ cd vgmplayer-rpi-re-c
   $ make
   ```

## 実行方法

* ヘルプメッセージを表示
  ```
  $ ./vgmplayer --help
  ```

* 実行例: YM2151 モジュールを演奏する
  ```
  $ ./vgmplayer --module=YM2151 /path-to-dir/mysong.vgz
  ```
